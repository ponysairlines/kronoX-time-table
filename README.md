# KronoX Calender
A fast, modern, self-hostable kiosk and live timetable for Högskolan Väst (HV), that replaces the legacy KronoX interface with live schedule feed for today and the upcomming day. NOTE This is currently designed for 16:9 Screens only, and built using Start TypeScript, React, Tailwind CSS and assistance from MCP Agent Lovable.dev. Note that this project is not affiliated nor endorsed by Högskolan Väst nor KronoX.
I am not responsible for any damage, everything executed is fully your own responsibility.

## Features

PWA Support
Installable Web-Application for Windows or Linux/ Mac

Live KronoX Integration
Fetches and parses live lecture schedules, Moment titles, and room locations with configurable polling intervals.

Live Staff Identification
Dynamically matches KronoX teacher signature codes to official university staff profiles without caching or storing third-party media.

Canvas LMS Sync
Integrates with Canvas using encrypted client-side session credentials to filter personal lab groups and display latest
Alltough this hasn't been verified to be working.

## Build from source
1. Prerequisites
* **Node.js**: v20 or later ([nodejs.org](https://nodejs.org/))
* **npm**: which is bundled with Node.js so no need to downlaod it. Not to be confused with NGNIX Proxy Manager.
* **Git**: for cloning the repository or you can just download it and use cmd/pwshell if you like.

2. Clone Repository using git
```sh
git clone <this-repository-url>
```
3. Navigate to where you downloaded the codebase, using git still
```sh
cd <repository-folder>
```
4. Run npm
```sh
npm run dev
```
Enjoy. Open http://localhost:8080 in your browser and see the dashboard.
HINT: you can also open http://your-device-ip-address:8080 and install it as a webapp (PWA).

## Additional

6. If you for some reason want let other clients with an 16:9 aspect ratio on your local network connect, you can setup a static IP-address in your routers interface/ web-managment interface. If If your ISP (internet Service Provider) doesn't support setting static- ip-address assignment you can use Pi-hole as a DHCP server, and hand out IP-addresses. If using Pi-hole you can also make so devices on your local-network can access this dashboard with a local URI. Insstead of typing ```http://your-device-ip-address:8080``` you type ie. ```mydash.home.arpa```, or if you want to make it accessible over the public internet aswell, you can use another domain-name or FQDN (FULLY QUALIFIED DOMAIN NAME) such as ```mydash.example.com``` where example.com is your domain name.

10. If your ISP does not support making custom dns queries or forwards it upstream you can use a proxy such as
11. NGNIX Proxy Manger or the Naitive NGNIX / any other proxies of your liking. Then in PI-hole or DHCP/Router just forward all traffic to the proxy-server and make the URI re-direct here, make sure web-socket support is enabled and any ACL (access control lists) are approriatly configured if you have such on your network.



*Built with assistance from [Lovable](https://lovable.dev).*

MIT License
Copyright (c) 2026 ponysairlines
