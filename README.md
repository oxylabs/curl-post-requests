[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

# How to Send Post Requests With cURL

- [How to Send Post Requests With cURL](#how-to-send-post-requests-with-curl)
  * [Sending POST requests](#sending-post-requests)
  * [Specifying the Content-Type](#specifying-the-content-type)
  * [Posting JSON](#posting-json)
  * [Posting XML](#posting-xml)
  * [Sending a file or multiple files via POST](#sending-a-file-or-multiple-files-via-post)
  * [Sending authentication credentials](#sending-authentication-credentials)
  * [What is a cURL POST request?](#what-is-a-curl-post-request)
  * [Practical use cases](#practical-use-cases)
  * [Why choose Oxylabs?](#why-choose-oxylabs)
  * [FAQ](#faq)
  * [Learn more](#learn-more)
  * [Contacts](#contacts)

cURL is a powerful command-line tool for transferring data over various network protocols, including HTTP, HTTPS, FTP, and more. Since POST is a request method of HTTP & HTTPS protocols, cURL makes sending POST requests a one-line command that you can [run in your terminal](https://oxylabs.io/resources/integrations/terminal?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877) easily. 

Find the [full article](https://oxylabs.io/blog/curl-post-requests?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877) on our website.

## What is a cURL POST request?

A cURL POST request sends a body to a server instead of only asking for a resource. In practice that
means one flag: `-d` (or `--data`) turns a `curl` call into a POST and carries the payload, whether
that payload is a form, JSON, XML or a file.

Most APIs are exercised this way before any client code exists — it is the shortest path from a
documented endpoint to a real response. The sections below cover the content type, JSON and XML
bodies, file uploads and authentication, each as a single command you can paste and run.

## Sending POST requests

First, install cURL if you haven’t installed it already. You can find the installation instructions in our [How to Use cURL With Proxy](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877) blog post.

The basic syntax for sending a POST request using cURL is as below:

```
curl -X POST -d "Hello" https://example.com/api
```

Notice the ```-X``` flag followed by ```POST```, it tells cURL to make a request using the HTTP protocol’s POST method, and the ```-d``` flag sets request data as ```Hello``` and sends it to the website https://example.com/api. The ```-X``` flag is the short form of the command line option ```--request```. 

## Specifying the Content-Type

Like any HTTP request, POST requests created using cURL can also have custom headers. For specifying the ```Content-Type``` header, you’ll have to set it using the header flag. 

```
curl -X POST -H "Content-Type: text/plain" -d "Hello" https://example.com/api
```

In the above command, there’s an additional ```-H``` flag which lets users [send custom HTTP request headers via cURL](https://oxylabs.io/blog/curl-send-headers?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877). In this case, by specifying the ```Content-Type``` header as ```text/plain``` you’re letting the web server know that the request body data is in TEXT format. 

## Posting JSON

It’s also possible to send JSON data in the request body. All you need to do is set the appropriate ```Content-Type``` header and pass the JSON data with the ```-d``` flag. cURL will make a POST request with the JSON data specified in the argument.

```
curl -X POST -H "Content-Type: application/json" -d '{"key":"value"}' https://example.com/api
```

If you need a straightforward way to create a JSON code from a cURL command, use this [cURL to JSON converter](https://oxylabs.io/tools/curl-converter/json?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877).

## Posting XML

Similar to JSON, you can also send XML in the request body. You’ll have to make changes to the request header and set it to ```application/xml```.

```
curl -X POST -H "Content-Type: application/xml" -d '<?xml version="1.0" encoding="UTF-8"?><root><name>John Doe</name><age>30</age></root>' https://example.com/api
```

## Sending a file or multiple files via POST

To send a file via cURL POST, you’ll have to use the ```-F``` flag. Pay attention to the capitalization of the letter “F”. All of the cURL flags or command line options are case-sensitive.

```
curl -X POST -F "file=@/path/to/img.png" https://example.com/api/upload
```

As you can see, the above command is uploading an image file. Right after the ```-F``` the file path of the image was given. You can also use multiple ```-F``` flags to send multiple files to the server as below:

```
curl -X POST -F "file=@/path/to/img1.png" -F "file=@/path/to/img2.png" https://example.com/api/upload
```

## Sending authentication credentials

You can use the ```-u``` flag or the ```--user``` option to specify the username & password for basic authentication. cURL will automatically create the Authorization header based on your input. 

```
curl -u username:password https://example.com/login
```

You’ll have to replace ```username``` and ```password``` with the actual authentication credentials. Also, don’t forget to replace the example URL with your own.

## Practical use cases

| Use case | The flags involved |
| --- | --- |
| Testing an API endpoint | `-d` with the request body, straight from the terminal |
| Sending JSON | `-d` plus `-H "Content-Type: application/json"` |
| Submitting a form | `-d "field=value"`, repeated per field |
| Uploading a file | `-F` with `@filename`, as multipart form data |
| Authenticated calls | `-u` for basic auth, or `-H "Authorization: Bearer ..."` |
| Reproducing a failing request | The exact body and headers, isolated from your application |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I make cURL send a POST?

Pass a body with `-d`; cURL switches to POST on its own. `-X POST` is only needed when you want a
POST with no body at all.

### What is the default content type?

`application/x-www-form-urlencoded`. Sending JSON or XML means setting `Content-Type` yourself with
`-H`, as shown above.

### What is the difference between `-d` and `-F`?

`-d` sends a plain body, usually form-encoded or JSON. `-F` builds a multipart form, which is what
file uploads need.

### How do I post the contents of a file?

`-d @file.json` sends the file as the request body; `-F "file=@photo.png"` uploads it as a form
field. The two are not interchangeable.

### How do I send credentials?

`-u user:password` for basic authentication, or an `Authorization` header with `-H` for a token.

## Learn more

- [What is cURL?](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877)
- [Proxy integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-post-requests&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
