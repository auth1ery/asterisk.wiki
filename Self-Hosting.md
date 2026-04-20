### Self-host instructions

This assumes you have a linux machine avaliable, and with a debian or ubuntu based distro. Currently a debian/ubuntu based distro is supported.

First, fork the repository:

```
git clone https://github.com/auth1ery/asterisk.git
```
> [!NOTE]
> Make sure you have git installed!

...and cd to the folder:

```
cd asterisk
cd backend
```
Then install dependencies...

```
npm install
```
> [!NOTE]
> Make sure you have NPM installed.

Once you've installed the dependencies, lets install the cloudflared service (systemd)

```
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
```
Once you've installed cloudflared (which is cloudflare tunnel), authenticate the system service:

```
cloudflared tunnel login
```
Then install it as a system service:

```
sudo cloudflared service install
```
Then finally, start the service:

```
sudo systemctl start cloudflared
sudo systemctl enable cloudflared
```

Once you've installed the cloudflare tunnel, lets start up the backend service (assuming you're still in /asterisk/backend)

Start the service:

```
pm2 start server.js --name asterisk
pm2 save
```
> [!NOTE]
> This assumes you have pm2 installed!

Wait 10 seconds, and go check if it's errored.

```
pm2 list
```
If it still says "online" everything is good. If it says "errored" you might have not installed all the dependencies correctly, try running `npm install` again.

There you go! Your own asterisk is ready to go! Either connect your cloudflare pages site to the cloudflare tunnel, or just go to the localhost link provided.