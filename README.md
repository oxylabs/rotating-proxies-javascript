# Rotating Proxies With JavaScript

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=JavaScript&color=brightgreen" />](https://github.com/topics/javascript) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)

- [What is proxy rotation?](#what-is-proxy-rotation)
- [Requirements](#requirements)
- [Finding Current IP Address](#finding-current-ip-address)
- [Using a Proxy](#using-a-proxy)
- [Rotating Multiple Proxies](#rotating-multiple-proxies)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is proxy rotation?

Proxy rotation means sending consecutive requests through different IP addresses instead of
hammering a target from one. Without it, a long run makes every request look like it came from the
same machine, and most sites eventually start rate-limiting that machine.

In JavaScript there are two ways to get there. Keep a list of proxies and pick a different one per
request, which is what this tutorial does with Axios — you control exactly which address is used
and when. Or point every request at a rotating entry node and let the provider change the exit IP
for you, which needs no list and no rotation logic at all. Oxylabs
[Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877) work the second way by default.

## Requirements

In this tutorial, we will be using [Axios](https://github.com/axios/axios) to make requests. If needed, the code can be easily modified for other libraries as well.

Open the terminal and run the following command to initiate a new Node project:

```shell
npm init -y
```

Next step is to install Axios by running the following command:

```sh
npm install axios
```

## Finding Current IP Address

To check if the proxy works properly, first, we need a basic code that prints the current IP address.

The website http://httpbin.org/ip is appropriate for this purpose as it returns IP addresses in a clean format.

Create a new JavaScript file and make changes as outlined below.

The first step would be to import `axios`.

```JavaScript
const axios = require("axios");
```
Next, call the `get()` method and send the URL of the target website.

```javascript
const url = 'https://httpbin.org/ip';
const response = await axios.get(url);
```

To see the data returned by the server, access `data` attribute of the `response` object:

```JavaScript
console.log(response.data);
// Prints current IP
```

For the complete implementation, see the [no_proxy.js](no_proxy.js) file.

## Using a Proxy 

For this example, we are going to use a proxy with IP 46.138.246.248 and port 8088. 

Axios can handle proxies directly. The proxy information needs to be sent as the second parameter of the `get()` method.

The proxy object should have a `host` and `port`. See an example:

```JavaScript
proxy_no_auth = {
    host: '46.138.246.248',
    port: 8088
}
```

If proxies need authentication, simply add an `auth` object with `username` and `password`.

```javascript
proxy_with_auth = {
    host: '46.138.246.248',
    port: 8088,
    auth: {
        username: 'USERNAME',
        password: 'PASSWORD'
    }
}
```

This `proxy_no_auth` or `proxy_with_auth` object can then be sent with the `get` method.

```javascript
const response = await axios.get(url, {
    proxy: proxy_no_auth
});
```

Run this code from the terminal to see the effective IP address.

You will notice that now, instead of your original IP, the IP address of the proxy is printed.

```sh
node single_proxy_axios.js
// Prints {'origin': '46.138.246.248'}
```

See the complete implementation in the [single_proxy_axios.js](single_proxy_axios.js) file.

If encountering an issue where you cannot target an HTTPS with an HTTP Proxy, use the [http_https_workaround.js](http_https_workaround.js) file.

This is a known issue, more info: https://github.com/axios/axios/issues/925

## Rotating Multiple Proxies

If multiple proxies are available, it is possible to rotate proxies with JavaScript.

Some websites allow downloading a list of proxies as CSV or similar format. 

In this example, we will be working with a file downloaded from one of the free websites. 

This file contains the proxies in this format. Note that proxy and port are separated by a comma.

```
20.94.229.106,80
209.141.55.228,80
103.149.162.194,80
206.253.164.122,80
200.98.114.237,8888
193.164.131.202,7890
98.12.195.129,44
49.206.233.104,80
```

To get a rotating IP proxy using this file, first, we need to read this CSV file in asynchronous code.

To read CSV file asynchronously, install the package [async-csv](https://www.npmjs.com/package/async-csv).

```sh
npm install async-csv
```

We will also need the `fs` package, which does not need a separate install.

After the imports, use the following lines of code to read the CSV file.

```javascript
// Read file from disk:
const csvFile = await fs.readFile('proxy_list.csv');

// Convert CSV string into rows:
const data = await csv.parse(csvFile);
```

The data object is an `Array` that contains each row as `Array`.

We can loop over all these rows using the `map` function.

Note that in the loop, we will call the get method of Axios to call the same URL, each time with a different proxy.

The `get` method of Axios is `async`. This means that we can not call the `map` function of `data` directly.

Instead, we need to use the `Promise` object as follows:

```JavaScript
await Promise.all(data.map(async (item) => {
       // More async code here
    }));
```

It is time to create the `proxy` object. The structure will be as explained in the earlier section.

```javascript
// Create the Proxy object:
proxy_no_auth = {
  host: item[0],
  port: item[1]
};
```

Above lines convert the data from `[ '20.94.229.106', '80' ]` format to `{ host: '20.94.229.106', port: '80' }`format.

Next, call the `get` method and send the proxy object.

```javascript
const url = 'https://httpbin.org/ip';
const response = await axios.get(url, {
  proxy: proxy_no_auth
});
```

For the complete code, please see the [rotating_proxies.js](rotating_proxies.js) file.

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Finding your own IP | A baseline request with Axios, so later changes are visible |
| A single proxy | One Axios request routed through a proxy with username and password |
| A proxy list | Several addresses held in an array and used in turn |
| Rotation | A different exit IP per request, rather than one address for the whole run |
| Verification | Each response printing the IP it came from, confirming rotation works |
| Reusing the pattern | The same approach adapted to other HTTP clients than Axios |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I need to write rotation logic myself?

Not with a rotating endpoint — every request through it leaves from a different IP already. Write it yourself when you hold a fixed list of addresses, or when you want deliberate control over which address serves which request.

### How do I keep the same IP for several requests?

Use a sticky session instead of the rotating entry node. Sessions are requested through the proxy username and hold one exit IP for a set period, which matters when a site ties a login or a shopping basket to the address it was created from.

### Does this work with libraries other than Axios?

Yes. Axios is used here because the proxy configuration is a single object, but the pattern — pick an address, attach credentials, send — is the same for `node-fetch`, `got` and the built-in `http` module. See [proxies with node-fetch](https://github.com/oxylabs/proxies-with-node-fetch) for that variant.

### How often should the IP change?

As often as the target's own limits require, and no more. Rotating on every single request is wasteful when a site is relaxed, and it breaks anything that depends on session continuity. Start with one address per session and tighten only when you see rate limiting.

### Why is my proxied request failing to authenticate?

Most often the credentials are in the URL rather than in the client's proxy configuration, or the proxy user has not been created in the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877) yet. Check the exit IP with `https://ip.oxylabs.io/location` before debugging anything further up the stack.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877), [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877) and the [proxy rotator](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877)
- [Proxies with node-fetch](https://github.com/oxylabs/proxies-with-node-fetch) and [proxy integration guides](https://github.com/oxylabs/proxy-integrations)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=rotating-proxies-javascript&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
