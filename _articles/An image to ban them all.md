---
title: An image to ban them all
description: Anatomy of a real world DOS through business vulnerabilities concatenation.
date: 2026-12-05
category: pentesting
tags:
  - web
  - writeup
  - real-world
  - csrf
cover: one_ring_ascii.png
published: true
---
A long time ago, an engagement regarding a web application security assessment gave me the opportunity to demonstrate a niche attack vector, resulting in an effective Denial of Service requiring no large bandwidth saturation nor botnets.
Concatenating low severity findings, I managed to generate a persistent logout trigger that followed every successful login to the application, recreating a simple functional prevention of access to the application. The proof of concept was nothing more than a specific request being sent from the browser to a logout endpoint, not enough to actually make the application literally unavailable but sufficient to disrupt the ordinary use and present the attack as a valid issue to mitigate.
## Environment

There are two environmental elements relevant for the context:

- User customization: the web application allows users to customize their avatar via an image upload;
- External Storage: the application and the file storage are not on the same server, so resources and images in particular are uploaded and requested via a specific retrieval route, not just reached through the same web server.

## Attack Chain

The **first vulnerability** lies within the file upload layer. Specifically, an upload operation within the web application is composed of two subsequent request:

- Metadata Specification: the first interaction is used to prepare the backend for the file reception. The client sends information such as the ID, the description and the username associated to the image.
- Content Upload: the image is effectively uploaded using the specific descriptor returned to the first request.


![](upload_sequence.png)

There are a few points to take into consideration. First of all, the metadata request is valid and accepted by the web app as long as it specifies the required parameters in a valid format. The content request is not necessary to validate the metadata, it gets registered no matter what.
Secondly, the application layer checks the metadata, not the upload destination: whenever a user avatar image is required by a web page, the first thing that gets fetched it's the metadata in the storage linked to the specific user. 

That's the critical element: no checks are made on the metadata. The duty of retrieving the file is left on the browser, and the URL of the image is constructed dinamically.

This brings us to the **second vulnerability**: a path traversal vector injectable within the image metadata. In particular, the parameter we're interested is the ID, arbitrarily modifiable by the client and used to build the image upload URL. Fundamental to this issue is that the final URL uses the web app URL as base: the retrieval endpoint is a functionality reachable on the same domain of the application.

Finally, the recipe employs a **last enabler**: the image retrieval endpoint requires authentication. The logic implementation in the web app handles this aspect through a simple but tricky solution: generate image requests with a valid session cookie attached. What this means is that the sections of the applications that are expected to instruct the browser regarding image retrieval will make it generate authenticated requests towards specific endpoints within the domain.

We're now ready to understand the exploit.

## Exploit

The exploitation consists of a simple path traversal:

```
../../../../../api/users/logout
```

The payload is positioned in the ID parameter required to generate the metadata for the avatar image upload.
The storage server, processing the request, will hold a set of information for the user avatar that looks like this:

```json
{
"ID": "../../../../../api/users/logout",
"description": "User Avatar",
"user_id": "abcdef1234567890",
"created_at": "1970-01-01 00:01:00",
"<..>":"<..>"
}
```

Now, the actual CSRF: it is enough to navigate to a web page that hosts the user image to trigger the image retrieval within the browser. The destination to request is built as:

$$avatar\_URL = retrieval\_endpoint + ID$$

Since the retrieval endpoint is within the app itself, the final request will look like this:

```
retrieval_endpoint: www.webapp.com/image/
ID : ../../../../../api/users/logout
avatar_URL: www.webapp.com/api/users/logout
```

Effectively generating a request ( authenticated! ) towards the logout endpoint, kicking the user out of its session and closing the web page with a redirection to the login screen.

## Extending the impact

To make sure that the POC affects multiple users I took into consideration the fact that not only user images could be uploaded, but also user group images. Furthermore, the first page the user lands on after a successful login was, indeed, programmed to retrieve the group the user belongs to and the group avatar image.

Given this, it was enough to execute the POC targeting a group that was shared by the major of users: every login would result in the exploit being triggered, followed by an immediate logout, preventing the correct loading of the landing page and excluding the user from the platform.

## Findings

We can formalize the findings as follows:

| Title                                    | Severity | CWE                                                                 |
| ---------------------------------------- | -------- | ------------------------------------------------------------------- |
| Path traversal in metadata specification | Medium   | CWE-22: Improper Limitation of a Pathname to a Restricted Directory |
| Authenticated CSRF                       | High     | CWE-352: Cross-Site Request Forgery                                 |

| Title                                    | Severity | CWE                                                                 |
| ---------------------------------------- | -------- | ------------------------------------------------------------------- |
| Path traversal in metadata specification | Medium   | CWE-22: Improper Limitation of a Pathname to a Restricted Directory |
| Authenticated CSRF                       | High     | CWE-352: Cross-Site Request Forgery                                 |
## Conclusion

Sometimes presenting a specific set of vulnerabilities via a specific outcome demonstration can be an effective communication mechanism, especially for executive readers. Checking the actual implementation of an exploit and the immediate consequences it has on a common functionality can be interiorized in a better way than reading all the single vulnerabilities alone.
I think that leveraging findings in a creative and controlled way is not just a technical demonstration; it's a proof that the assessment has been conducted in a thoughtful way, adding great value to the project delivery and also allowing the tester to become better at correlating smaller findings into cool attack chains.