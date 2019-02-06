1. Install [`ngrok`](https://ngrok.com) with `brew cask install ngrok`

2. Run `ngrok http 8000` and add the `ngrok` id to the `REACT_APP_NGROK_ID` environment variable (in this case `ea1774d9`). Restart docker.

```
ngrok by @inconshreveable                                                                             (Ctrl+C to quit)

Session Status                online
Account                       tom (Plan: Free)
Version                       2.2.8
Region                        United States (us)
Web Interface                 http://127.0.0.1:4040
Forwarding                    http://ea1774d9.ngrok.io -> localhost:8000
Forwarding                    https://ea1774d9.ngrok.io -> localhost:8000
```

3. Start a local django server running on port `8000` to receive requests from ngrok. Now any webhook coming from Plaid will forward through ngrok (`http://ea1774d9.ngrok.io`) to django (`localhost:8000`)
