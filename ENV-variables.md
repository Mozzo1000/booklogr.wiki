`booklogr` uses environment variables to customize and set important variables across the app and between services. The variables and how they work are described below.

> ⚠️ The environment variables need to be changed in order to deploy `booklogr` to production.

# .env file
| Variable   | Options   | Default   | Description   |
|------------|-----------|-----------|---------------|
|FLASK_APP   |Text       |api.app    |Sets the directory where the Flask entrypoint is located. This generally should not be changed. |
|FLASK_DEBUG |0 or 1     |1          |Sets debug to true. **Remove this when deploying in production!**       |
|DATABASE_URL|[SQLAlchemy Database URL](https://docs.sqlalchemy.org/en/20/core/engines.html)|postgresql://admin:password@booklogr-db/booklogr |Used by the API server and points to where the database is hosted. This needs to correspond to `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` env variables. **Note**: when using docker it is important that the host part uses the same name as the database container. |
|AUTH_SECRET_KEY   |Text       |this-really-needs-to-be-changed |The secret key for authentication server. Used by both the authentication and API servers. **Change this to something completely random when deploying to production**|
|AUTH_ALLOW_REGISTRATION |True or False |True       |Allows non-authenticated users to sign up for an account. Set to `False` to not allow sign ups. |
|AUTH_REQUIRE_VERIFICATION |True or False     |True       |When registration is allowed, also require the user to verify their email adress. Set to `False` to not require verification. |
|GOOGLE_CLIENT_ID |Text     |xxx.apps.googleusercontent.com |Change this to your own Google Client ID if you want to allow authentication with Google |
|GOOGLE_CLIENT_SECRET |Text     |xxx       |Change this to your own Google Client Secret if you want to allow authentication with Google |
|POSTGRES_USER |Text     |admin       |The user to authenticate against the database with |
|POSTGRES_PASSWORD |Text     |password       |The password for the user to authenticate against the database.  |
|POSTGRES_DB |Text     |booklogr       |The name of the database |
|AUTH_DEFAULT_USER | Text (email address) | Commented out | Uncomment and type in an email adress if you want to create a specific user on startup. Example use case is the demo instance. |
|AUTH_DEFAULT_PASSWORD | Text (email address) | Commented out | Password for the user set with AUTH_DEFAULT_USER |

# Environment variables in docker-compose.yml
The project comes with a preconfigured `docker-compose.yml` file to allow for quciker deployment both for production and development. There are some environment variables  inside the `docker-compose.yml` that does not exist in the `.env` file. These belong to the [Auth Server](https://github.com/Mozzo1000/auth-server) services.

## Service: auth-db
| Variable   | Options   | Default   | Description   |
|------------|-----------|-----------|---------------|
|POSTGRES_USER |Text     |admin       |The user to authenticate against the database with |
|POSTGRES_PASSWORD |Text     |password       |The password for the user to authenticate against the database with  |
|POSTGRES_DB |Text     |auth-server       |The name of the database |
> ⚠️ These variables **SHOULD NOT** be the same as the once specified in the `.env` file. 

## Service: auth-api
| Variable   | Options   | Default   | Description   |
|------------|-----------|-----------|---------------|
|DATABASE_URL|[SQLAlchemy Database URL](https://docs.sqlalchemy.org/en/20/core/engines.html)|postgresql://admin:password@auth-db/auth-server |Used by the authentication server and points to where the database is hosted. This needs to correspond to `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` env variables used for the `auth-db` service. |

## Service: booklogr-web
| Variable             | Options   | Default   | Description   |
|----------------------|-----------|-----------|---------------|
|BL_API_ENDPOINT     |URL           |http://localhost:5000/  |URL to the booklogr API service.               |
|BL_AUTH_ENDPOINT     |URL        |http://localhost:5001      |URL to the `auth-api` service.              |
|BL_GOOGLE_ID |Text           |XXX.apps.googleusercontent.com           |Change this to your own Google Client ID if you want to allow authentication with Google. Set this to the same as in the `.env` file in the root directory.               |
|BL_DISABLE_HOMEPAGE |true or false |false           |Removes the homepage and redirects directly to login page or library (if you are already logged in).               |
|BL_DEMO_MODE |true or false |false |Adds information to login screen and removes features such as Google Login, used for demo purposes. |

If building the web from source, the .env file has different naming convention
## .env file for frontend
The frontend has it's own `.env` file located in the `web` directory. This is because [Vite](https://vitejs.dev/), the frontend tooling used in this project requires environment variables to be prefixed with `VITE_`. This causes some duplicate environment variables.
| Variable             | Options   | Default   | Description   |
|----------------------|-----------|-----------|---------------|
|VITE_API_ENDPOINT     |URL           |http://localhost:5000/  |URL to the booklogr API service.               |
|VITE_AUTH_API_URL     |URL        |http://localhost:5001      |URL to the `auth-api` service.              |
|VITE_GOOGLE_CLIENT_ID |Text           |XXX.apps.googleusercontent.com           |Change this to your own Google Client ID if you want to allow authentication with Google. Set this to the same as in the `.env` file in the root directory.               |
|VITE_DISABLE_HOMEPAGE |true or false |false           |Removes the homepage and redirects directly to login page or library (if you are already logged in).               |
|VITE_DEMO_MODE |true or false |false |Adds information to login screen and removes features such as Google Login, used for demo purposes. |

