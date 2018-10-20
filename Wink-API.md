# Wink API
Proteus IV uses an API provided by the manufacturer of the Wink Home Automation system. The documentation is at [https://winkapiv2.docs.apiary.io/#](https://winkapiv2.docs.apiary.io/). It is a RESTful service that uses OAuth to securely access the API for a specific user. Which makes sense. I have an account with Wink that is linked to my home, and I don't want anyone else turning my lights on and off.

Access to the Wink API requires a developer account on the Wink Developer Portal [https://developer.wink.com](https://developer.wink.com). Once there, you create an application that will be allowed to link to the API. It asks you to provide one or more redirect URLs (used for the OAuth workflow, more on that later), and provides you with a Client ID, Client Secret, and an Authorization URL and Access Token URL.

What to do with it next is the fun part.

