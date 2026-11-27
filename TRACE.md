
# Part A – Trace a URL

## 1. DNS Lookup

I used the nslookup command in the VS Code terminal to find the IP addresses of the Davao Oriental State University website.

Command used:

nslookup www.dorsu.edu.ph

DNS Lookup Results:

Server: Unknown
Address: 10.222.163.173

Non-authoritative answer:

Name: www.dorsu.edu.ph

IPv4 Addresses:
- 104.21.30.104
- 172.67.172.191

IPv6 Addresses:
- 2606:4700:3036::ac43:acbf
- 2606:4700:3036::6815:1e68

The DNS lookup was successful because it returned the IP addresses associated with the website domain. These IP addresses help the browser locate the website on the internet.

## 2. The Journey of a URL

### 1. The URL

The first step happens when a user enters a website address into a browser. In this assignment, I used https://www.dorsu.edu.ph, which is the official website of Davao Oriental State University. The protocol is HTTPS, the domain name is www.dorsu.edu.ph, and the path is the root path (/). The URL tells the browser which website the user wants to visit and how to access it.

### 2. DNS Lookup

After entering the URL, the browser needs to find the IP address of the website. It uses the Domain Name System (DNS), which translates a human-readable domain name into an IP address that computers can understand. I used the nslookup command to find the IP addresses of www.dorsu.edu.ph. The results returned two IPv4 addresses: 104.21.30.104 and 172.67.172.191, along with two IPv6 addresses.

### 3. Connection

After getting the IP address, the browser establishes a connection with the website's server. Since the website uses HTTPS, it also performs a security process called a TLS handshake. This process helps establish an encrypted connection between the browser and the server. The letter S in HTTPS stands for Secure, meaning that information sent between the browser and website is protected through encryption.

### 4. HTTP Request

Once the connection is established, the browser sends an HTTP request to the server to ask for the webpage. The common method used to retrieve a webpage is GET, which requests information from the server. The browser also includes the requested path, which in this example is /. The request allows the server to know what content the browser wants to access.

### 5. HTTP Response

After receiving the request, the server sends an HTTP response back to the browser. This response contains a status code, headers, and the requested content, usually HTML for a webpage. A status code of 200 means that the request was successful. The headers provide additional information about the response, such as the content type. The browser uses the returned HTML to begin displaying the website.

### 6. Rendering

After receiving the HTML, the browser starts processing the webpage and turning the code into something visible on the screen. It creates the Document Object Model (DOM) from the HTML and the CSS Object Model (CSSOM) from the CSS files. The browser then calculates the layout of the elements and paints them on the screen. It also makes additional requests for resources such as CSS, JavaScript, and images because these files are needed to complete the webpage. Finally, the user can see and interact with the finished website.

## 3. Diagram

![My URL trace diagram](images/trace-diagram.png)

## 4. Questions

### 1. In your trace, which computer is the client and which is the server?

The client is my computer, which runs the web browser that I use to visit the DOrSU website. It sends requests to access the webpage. The server is the computer that hosts the website and provides the information requested by the client. In this example, my browser acts as the client, while the web server provides the DOrSU website.

### 2. If the DNS lookup fails, what does the user see in the browser?

If the DNS lookup fails, the browser cannot find the IP address connected to the website's domain name. Because of this, the browser may not be able to connect to the website. Instead of showing the webpage, it may display an error message such as "This site can't be reached" or "DNS_PROBE_FINISHED_NXDOMAIN." The user may need to check the internet connection or verify whether the website address is correct.

### 3. What is the difference between status codes 200, 301 and 404? Give a real-life situation for each.

Status code 200 means that the request was successful and the server was able to provide the requested webpage. For example, when I visit the DOrSU homepage and it loads successfully, the server may return a 200 status code.

Status code 301 means that a webpage has permanently moved to another URL. For example, when a website changes its address, visitors who open the old address are automatically redirected to the new one.

Status code 404 means that the requested webpage cannot be found on the server. For example, when I try to open a page that has been deleted or when I enter an incorrect website address, the browser may display a 404 Not Found error.

## A3 – Trace Diagram

![My URL trace diagram](images/trace-diagram.png)

