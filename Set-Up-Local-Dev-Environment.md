## Set Up Local Dev Environment

Install tools and dependencies (via [homebrew](https://brew.sh/)):

```bash
> /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
> brew tap homebrew/bundle
> brew bundle
```

Next, create a local Postgres database:

1. Open `postgres.app` (just installed via `brew`)
2. Open `postico.app`
3. Create a database, named `wilbur`, through `positico`

Add environment variables:

```bash
# DJANGO APP KEYS

export DJ_ENV=dev
export DJ_DB_NAME=wilbur # database you just created
export DJ_DB_USER=tom # this is likely the user you use to login to your computer
export DJ_DB_PASSWORD=root
export DJ_DB_HOST=docker.for.mac.localhost # special docker set up
export DJ_DB_PORT=5432
export DJ_SECRET_KEY=+cg9iso$a55f3ay&)pdg3k&=lq_c*55j7oyuib=a(pi#2$oj^0

# PLAID APP KEYS

export PLAID_CLIENT_ID=5b9b1df200123c4672353c2c
export PLAID_PUBLIC_KEY=5f198f5da4f3be8da6ecaaadbdfd58
export PLAID_SECRET=5ea62a857d2361250eb7ed9358133c
export PLAID_ENV=sandbox

# REACT APP KEYS
export REACT_APP_NGROK_ID=1b2ee782
export REACT_APP_PLAID_ENV=sandbox
export REACT_APP_PLAID_PUBLIC_KEY=5f198adbdf5da4ff3be8da6ecaad58

# LETS ENCRYPT CERTIFICATE PATHS

export SSL_CERTIFICATE=/etc/nginx/certs/local/wilbur.crt
export SSL_CERTIFICATE_KEY=/etc/nginx/certs/local/wilbur.key
```

If `nginx/certs/local` is empty, you need to generate a self-signed certificate.

1. Go to [zerossl.com](https://zerossl.com/free-ssl/#self).
2. You should enter `wilbur.local` and `*.wilbur.local`.
3. Download the key and certificate, and rename them: `key.txt` to `wilbur.key` and `crt.txt` to `wilbur.crt`. Move the files to a `nginx/certs/local`.

Update `/etc/hosts` by adding:

```bash
0.0.0.0 wilbur.local api.wilbur.local www.wilbur.local
```

Snag the repo, start Docker, and build the containers:

```bash
> git clone https://github.com/tmm/wilbur.git
> cd wilbur
> docker-compose build
```

Apply database migrations, create superuser, and generate static files (for admin console, etc.):

```bash
> docker-compose run api python manage.py makemigrations
> docker-compose run api python manage.py migrate
> docker-compose run api python manage.py createsuperuser
> docker-compose run api python manage.py collectstatic
```

If everything worked as planned, you should be able to `docker-compose up` and access the admin app.

```bash
> docker-compose up -d
> docker-compose ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                  PORTS                                      NAMES
6c2e871834bf        wilbur_nginx        "bash -c 'envsubst <…"   7 seconds ago       Up Less than a second   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   nginx
f427d34b5351        wilbur_api          "uwsgi --ini uwsgi.i…"   7 seconds ago       Up 6 seconds            8000/tcp                                   api
c4be8e628d86        wilbur_web          "uwsgi --ini uwsgi.i…"   7 seconds ago       Up 6 seconds            5000/tcp                                   web
```

At this point, you can check out the [admin site](https://api.wilbur.local/admin) or the actually [site](https://wilbur.local/). Chrome (or whatever browser you are using) might block you from the site. Once you [accept the self-signed certificate](https://github.com/tmm/tmm.github.io/blob/e1a673aab9fdcaa4889195db4dc1de59de123b82/blog/_posts/2018-05-21-certificates-for-localhost.md) [through keychain](https://www.accuweaver.com/2014/09/19/make-chrome-accept-a-self-signed-certificate-on-osx/), you should be all set.
