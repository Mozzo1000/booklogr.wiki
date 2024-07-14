In order for `booklogr` to function, we use a few third-party services.
<img src="https://raw.githubusercontent.com/Mozzo1000/booklogr/main/assets/dependency_chart.svg" />

# Frontend
## OpenLibrary
[OpenLibrary](https://openlibrary.org/) is an open library catalog containing millions of books. There open API is powering the search and detailed book descriptions in `booklogr`.

## MastodonShare
As the social media platform Mastodon is decentralized, there are many different instances that a user can use. [MastodonShare](https://mastodonshare.com/)  makes it easy for `booklogr` to generate a link that works with all instances. The link redirects the user to there prefurced mastodon instance, if the user has not selected an instance before on the MastodonShare service they will have a choice on their first time.
This service is used to enable the user to share what they have finished reading.

# Backend
## Auth Server
[Auth Server](https://github.com/Mozzo1000/auth-server) is an opinionated authentication server handling JWT token authentication. In `booklogr` it is used for handling login, registration and JWT issuing.
Auth Server allows for login via an Google account.

