#Web principles   Antoine Bour / Oct 16*

###[1. HTTP](#chapter-1)     
#####[a. Reminder over TCP/IP](#chapter-1a)
#####[b. History](#chapter-1b) 
#####[c. HTTP Request](#chapter-1c)        
#####[d. HTTP Response](#chapter-1d)        
###[2. HTTPS](#chapter-2)        
#####[a. Secure Socket Layer](#chapter-2a)        
#####[b. Pro and Cons](#chapter-2b)        
#####[c. Certificates](#chapter-2c)
#####[d. CSR, Certificate Signing Request. How to request officially for a certificate.](#chapter-2d)
###[3. Domain Name Server](#chapter-3)
###[4. Web – Browser](#chapter-4)
#####[a. CORS: Cross Origin Resource Sharing](#chapter-4a)
#####[b. Resource Building / Lifecycle](#chapter-4b)
#####[c. HTTP Header Caching (.htaccess file)](#chapter-4c)
#####[d. HTTP Server Side Caching](#chapter-4d)
#####[e. CDN (Akamai, google CDN), Content Delivery Network](#chapter-4e)
#####[f. SOAP vs REST](#chapter-4f)
#####[g. Import a certificate on Was](#chapter-4g)

---

###<a id="chapter-1">1. HTTP </a> ###
	
#####    <a id="chapter-1a">a. Reminder over TCP/IP </a>#####
	
| Name | Description |
| ------ | ----------- |
| IP | Internet Protocol = Sender Address + Receiver address + messageThis defines an IP routing that let define the communication between 2 pointsIP = 1500 octets max |
| IP address | Unique receipt address from a computer |
| UDP/IP | Protocol using IP + port Number + message(http server: 80 / telnet server: 23, email 1263 …) |
| TCP/IP | UDP + Check that receiver is able to read the message + Cut of big messages in order to use IP + Check of messages by the receiver + rebuild of splitted messages + send of acknowledgement to the server  |
| HTTP | HyperText Transfer Protocol based on the [OSI7](https://en.wikipedia.org/wiki/OSI_model) application layer. IT allows localized file transfer (url) from a browser to a webserver. Only a GET is possible  **Protocole://server-address:port/path/resource**  The V0.9 version was only to transfer html format between client and a web server. Since V1.0, the messages contains [Header](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) that indicates the content of the message (coded in MIME format). GET + POST + HEAD |


#####<a id="chapter-1b">b. [History](https://hpbn.co/brief-history-of-http/) </a> #####

| **1991** | **HTTP 0.9** | Read only (GET)Html onlyConnection closed after the transfer is completed |
| --- | --- | --- |
| **1996** | **HTTP 1.0** | HeadersNot only Html: images, …Read, Input, DeleteSeparate TCP connection for each request |
| **1997** | **HTTP 1.1** | Increased HEADER restrictions/possibilitiesPerformance optimizationsPersistant connection and request pipeliningInteraction possible with serverDynamic content possibleCaching mechanism  |
| **2015** | [**HTTP 2.0**](https://en.wikipedia.org/wiki/HTTP/2) | **Improving transport performance** |

#####<a id="chapter-1c">c. HTTP Request </a>#####

- HTTP Request = Request line  + Request Header + request Body.
- Request Line = Method + URL + protocol Version (1.1)
- Request Header = Complement of Information (browser, OS, …)
- Request body = Optional informations.
- Exemple:

 

- Available methods:
  - GET:                Request From the resources at specified URL.
  - HEAD:                 Header request from the resources at specified URL.
  - POST:                Send datas (to be accepted) at the application hosted at URL.
  - PUT:                Send data (to be stored) to specific URL ( [More infos](http://stackoverflow.com/questions/630453/put-vs-post-in-rest))
  - DELETE:        Delete the specified resource at specified URL

- Some available request Headers:

| Accept | Content type accepted by the browser (MIME) |
| --- | --- |
| Authorization | Identification of browser by the server |
| Content-Encoding | Encoding type of the request body |
| From | Email from client |
| Orig-Url | Origin Url from the request |
| User-Agent | Client&#39;s information like Name and browser version, OS.. |
| […](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields#Request_fields) |   |

![header.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/header.png "")

####<a id="chapter-1d">d. HTTP Response </a>#####

- HTTP Response = Status line (Protocol + status code + signification)

+ Header Response (Optional lines about the response or the server status)

+ Header Body (asked Document)

- Exemple:

![header2.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/header2.png "")


- Available Response Header:

| Content-Encoding | Description  |
| --- | ----- |
| Content –Language | Type of response body |
| Date | Transfer date start |
| Expires | Consumption limit date |
| Forwarded | Intermediary server between browser and server |
| Server | Server characteristics |
| […] |(https://en.wikipedia.org/wiki/List_of_HTTP_header_fields#Response_fields) |   

-
- Some Status codes:

|Code|Description|
|----|-------|
| 20X | Success of the request |
| --- | --- |
| 40X | Client Issue, REQUEST is wrong |
| 50X | Server issue |
|   |   |
| 200 | OK, request successful |
| 201 | CREATE, following a POST |
| 202 | ACCEOTED, request accepted but backend procedure not done (yet) |
| 203 | PARTIAL INFORMATION, after a GET indicates that the response is not complete |
| 204 | NO RESPONSE, received, but no informations to return from the server|
|   |   |
| 400 | BAD REQUEST |
| 401 | UNAUTHORIZED, User permission issue |
| 404 | NOT FOUND |
|   |   |
| 500 | INTERNAL ERROR, server issue, the server cannot handle the request |
| 501 | NOT IMPLEMENTED, asked service not implemented (yet) |
| 502 | BAD GATEWAY, proxy issue |
| 503 | SERVICE UNAVAILABLE (too much traffic..) |
| 504 | GATEWAY TIMEOUT |
| […](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) |   |


### <a id="chapter-2"></a>2. HTTPS ![URL.png] (https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/URL.png "") <a id="chapter-2"></a>###

HTTP protocol doesn&#39;t encrypt data&#39;s between the Client&#39;s Browser and the Server.

HTTPS = HTTP + SSL(TLS)
    
#####<a id="chapter-2a">a.    Secure Socket Layer </a>#####

Server and client share a secure secret key. Only them knows the decrypting key.SSL protocol is encapsulating http protocol informations. SSL certificates link Domain Name + Server Name + Host name together. SSL certificates link enterprise name and address.

![HTTPSchema.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/HTTPSchema.png "")

#####<a id="chapter-2b">b.    Pro and cons </a>#####

|Pro HTTPS|Cons|
|----|----|
|Unhackable/unreadable by unwished persons|Uses a lot of server resources (encryption) |
|Data integrity|latenties|
|Ranking on search engine|IE6 can not manage HTTPS browser caching|
|Trust|A SSL certificate is not gratis|
|Client identification with certificates|Mix Mode issues (global HTTPS page containing asset from http pages) = Warning for insecure content|
||Proxy cache issue|
|[...](http://scraping.pro/http-vs-https/ "")||
-
- SSL 1 way:Only the server is authentified by sending it’s certificate. The communication is encypted in the 2 ways (client server and server client)

- SSL 2 ways: Client and server have a certificate. This is used when the server need a client authentication.


#####<a id="chapter-2c">c.    Certificates </a>#####

They are datafiles that link the secure key to the informations of an organization/server.
A certificate activates the security and the HTTP protocol (443) in client’s browser.
-	The SSL certificate has to be installed on the web server in order to initialize a secure session with the browser
-	The server will submit a verification to the certification authority
-	Once the SSL certificate installed in the website, visitors can access to the site through a HTTPS connexion indicating to the server that the connexion has to be secure (the browsing address bar became green, http is replace to https, the organization name is indicated in the address bar, a lock is indicated).

![HTTPSchema2.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/HTTPSchema2.png "")

In this example, [GlobalSign](https://www.globalsign.com/en/) is a known Certificate Authority (CA) who emits digital certificates to enterprises or persons after having checked their identity.

- Known certificate authorities are Symantec, GlobalSign, Digicert, Comodo, [verisign](https://www.verisign.com)

#####<a id="chapter-2d">d.    CSR, Certificate Signing Request. How to request officially for a certificate. </a>######

It is a block of encoded text given to a Certificate Authority when applying for an SSL certificate to the wished domain (rbc.com).

It is generated usually on the server where the certificate is installed and contains information&#39;s which are included in the certificate, like the company name, the locality, the country. It also contains the public key that will be included in the certificate. A private key id created at the same time in order to make the key pair. The certificate created with a particular CSR will only work with the private key that was generate with it. If the private key is loosed, the certificate key will not work.

- Information of the certificate for the application, including the public key
- The CSR has to be copied/paste in the web form of inscription
- To generate private and public key for a web server: [https://support.rackspace.com/how-to/generate-a-csr-with-openssl/](https://support.rackspace.com/how-to/generate-a-csr-with-openssl/)

|Description|Code|
|----|----|
|Country Name (2 letter code) [AU]:| LU|
|State or Province Name (full name) [Some-State]:| Luxembourg|
|Locality Name (eg, city) []:| York|
|Organization Name (eg, company) [Internet Widgits Pty Ltd]:| RBCLtd|
|Organizational Unit Name (eg, section) []:| IT|
|Common Name (eg, YOUR name) []:| rbc.com|
|Email Address []:||

-
- The private key has to stay private. Do not share it.
- The common name has to be the web server name.
- The CSR is created. Open it and copy/paste it in the inscription form when asked.



###<a id="chapter-3">3.    Domain Name Server</a>###

- It converts a site web name into an IP address
- Host Name to IP = Host resolution
- IP to Host Name = Inverted resolution
- DNS Resolving can be seen as a tree (first point is root server) with up to 127 levels

 ![DNS.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/DNS.png "")
 
- 13 [root servers](http://www.root-servers.org/), they contain the address of first level DNS Server (.com / .fr / .edu...). some of them uses [Anycast](https://en.wikipedia.org/wiki/Anycast) (lot of DNS Servers shares the same IP) since recent Hacker attacks.
- Lot of local caches exists before to call a real DNS server. Your internet provider is handling Cache on its own local. So if 2 users from SFR are asking for the same URL, this is going very fast.
- How to get a domain Name:

-
  - ICANN is handling first level URL (.com / .net…)
  - And delegates to different operator (named Registry).  For **.fr** it&#39;s the AFNIC.
  - The AFNIC in France delegates to seller (named Registrar), like OVH, 1&amp;1…
  - You give your IP to the registrar and you will get a Name.

### <a id="chapter-4">4. Web – Browser</a>###

#####<a id="chapter-4a">a. CORS: Cross Origin Resource Sharing </a> #####

- Browser forbids the access to resources that doesn&#39;t are in the same domain as the server (If your own rbc.com site contains flow from facebook).
- The &lt;script&gt; tag is not concerned by this restriction: JSONP (only GET)
- CORS has been normalized by W3C, all compatible browser can execute cross domain HTTP requests.
- CORS uses personalized HTTP header. They allows the browser and server to know enough each one over the other in order to know if the request or the response (that is cross domain) has to success or not;
- Browser that supports CORS:
  - IE10 (+)
  - FIREFOX 3.5 (+)
  - CHROME (3+)
  - SAFARI(4+)
  - …
- Allow full cros origin support : ACCESS-CONTROL-ALLOW-ORIGIN in each http RESPONSES
- Sometimes a browser supporting CORS can ask for a preflight request in order to ask the server the permission to send the real request. This happens if:
  - Http method is not GET POST OR HEAD
  - Content-type not in Text/Plain, multipart/form-data/application/x-www-form-urlencoded
  - Cookies and authentication:
    - By default, cross domain request can not propagate cookies / ssl client certificates:
    - On the client side, with JQUERY:fill xhrfields to true.
    - On the server side, provide the following header to true: **Access-Control-Allow-Credentials: true**

**CORS is strict; CORS cannot be read by the client without explicit Server authorization.**

- Examples: Run the following web page in a browser (through a server) and check the request/responses:

 ![CORS.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/CORS.png "")

Lequipe.fr is allowing cross origin request /  lessentiel.lu is not allowing them:

 ![CORS2.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/CORS2.png "")

- A Server can define if he allows Cross Origin Requests […](https://www.html5rocks.com/en/tutorials/cors/)
- The server can define a list of allowed client&#39;s
- [JSONP](http://www.w3resource.com/JSON/JSONP.php) is an (obsolete) way to handle CORS

#####<a id="chapter-4b">b. [_Resource Building_](https://varvy.com/pagespeed/display.html) / Lifecycle  </a>#####

| A request is made when a link is clicked | REQUEST |   |
| --- | --- | --- |
| Page and resources are downloaded | RESPONSE |   |
| Web browser use the page resources to build the page | BUILD | Build the DOM (What to display)Build the [CSSOM](https://varvy.com/performance/cssom.html) (CSS Object Map) (Manner to display)Build the Render Tree (Combines the DOM and CSSOM) |
| Page is rendered to the user | RENDER | Layout / reflowPaint |
| **The attached links are very useful in order to understand the lifecycle and get tools to optimize the page rendering** |

-
- Lot of performance issues can be avoided:
  - [https://varvy.com/pagespeed/style-script-order.htm](https://varvy.com/pagespeed/style-script-order.html)
    - Rendering CSS vs JavaScript
  - [https://varvy.com/pagespeed/optimize-css-delivery.html](https://varvy.com/pagespeed/optimize-css-delivery.html)
    - Optimize CSS rendering
  - [https://varvy.com/pagespeed/render-blocking-css.html](https://varvy.com/pagespeed/render-blocking-css.html)
    - Rendering can be blocked by CSS
  - [https://varvy.com/pagespeed/render-blocking.html](https://varvy.com/pagespeed/render-blocking.html)
    - And by Javascript.
  - Global Optimization tool:
    - [https://www.npmjs.com/package/psi](https://www.npmjs.com/package/psi)
    - This is google!

#####<a id="chapter-4c">c. HTTP Header Caching (.htaccess file) </a>#####

- [https://varvy.com/pagespeed/leverage-browser-caching.html](https://varvy.com/pagespeed/leverage-browser-caching.html)
- [https://varvy.com/pagespeed/cache-control.html](https://varvy.com/pagespeed/cache-control.html)

#####<a id="chapter-4d">d.HTTP Server Side Caching  </a>#####

- Caching on Server Proxy
- Does not overload the Server itself, cached data are stored in the Proxy
- [Use of Reverse Proxy](https://en.wikipedia.org/wiki/Reverse_proxy)
- How it works (example with Apache Traffic Server)

 ![ServerSideCaching.png](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/webprinciples/ServerSideCaching.png "")

-
  - A client browser sends an HTTP request addressed to a host called host.com on port 80. Traffic Server receives the request because it is acting as the origin server (the origin server&#39;s advertised hostname resolves to Traffic Server).
  - Traffic Server locates a map rule in the [config](https://docs.trafficserver.apache.org/en/5.3.x/reference/configuration/remap.config.en.html#std:configfile-remap.config) file and remaps the request to the specified origin server (com).
  - If the request cannot be served from cache, Traffic Server opens a connection to the origin server (or more likely, uses an existing connection it has pre-established), retrieves the content, and optionally caches it for future use.
  - If the request was a cache hit and the content is still fresh in the cache, or the content is now available through Traffic Server because of step 3, Traffic Server sends the requested object to the client from the cache directly.

#####<a id="chapter-4e"> e. CDN (Akamai, google CDN), Content Delivery Network </a>#####

- Refer To DNS and Anycast. Same principle
- Computers linked in a network, Computers cooperates in order to provide content to the user
- They provide cache Servers to Enteprises. This kind of solution is used by Microsoft, allocine, voyages-sncf/adobe/apple…
- GoogleCDN solution allows to configures it owns CDN for free (by use of the google cloud).
- They are intermediary between a Server and the final Client
  - Cache Solution in multiple Location
  - They mitigate the load of the Server
  - And accelerates the website response.
- The user is asking for a website. Instead of contacting the server for a HTML page with images… a user is linked to a CDN server which is probably nearer than the server
  - If the informations are in the CDN, then they are returned to the user
  - They are not in the CDN? Search is done in another CDN from same organization ( [Akamai](https://www.akamai.com/)..)
  - Is the information not known in the CDN organization? The info is sent to the origin server and saved in CDN cache.

#####<a id="chapter-4f"> f.SOAP vs REST </a>#####

- SOAP is a protocol, REST is an architecture style.
- The flow between SOAP client and SOAP Server is based on XML message. So the dependence for the Client in case of Server update is important. Same for the server in case of Client update
- Less dependence for REST which ask to use HTTP standards methods. A Restful API ask only to the Server to indicated the API entry point and the expected data types.

**More details in a upcoming training.**

##### <a id="chapter-4g">g. [_Import a certificate on Was_](http://www.ibm.com/support/knowledgecenter/en/SSCP65_4.0.3/com.ibm.rational.rrdi.admin.doc/topics/t_replace_was_cert.html) </a>