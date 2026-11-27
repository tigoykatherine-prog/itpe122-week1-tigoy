# DEVTOOLS.md

## Part B – My DevTools Investigation

Website: https://www.dorsu.edu.ph  
Browser: Chrome  
Date checked: 11/27/26

I used the same website from Part A and opened Developer Tools by pressing `F12`.


## B1. Elements Panel

I opened the DOrSU website and used the Elements panel in Chrome Developer Tools. I inspected the main heading, "Start your DOrSU journey."

Tag name: `h1` 
One attribute: `class`
Parent element: `div` 

### Text Editing Activity

I also tried changing the heading text to my name, Katherine Tigoy. The change was only temporary and disappeared when I reloaded the website.

### Why Did the Change Disappear?

The change disappeared after reloading because I only edited the webpage using Chrome DevTools. The change was temporary and was not saved to the website's original files.

### Screenshot

Save the screenshot of the edited element as:

`screenshots/b1-elements.png`

## B2. Style Panel

I used the Styles panel in Chrome Developer Tools to check the CSS properties of the DOrSU website.

I observed the following:
 
 Color: #fff(white)
 Font family: /Source Serif 4', Georgia, serif
 Font Size : 32px

### Crossed-Out CSS Property

- Property: #444
- Explanation: The CSS property is crossed out because another CSS rule overrides it, so the browser does not apply that value.

### Background Color Change

I changed the background color of the selected element to yellow using Chrome DevTools. The change appeared immediately on the webpage, but it is temporary and will disappear after reloading.

### Screenshot

screenshots/b2-styles.png

## Network Panel
I used the Network panel in Chrome Developer Tools to check how the DOrSU website loads its files. I enabled Disable cache and selected Slow 4G before reloading the webs.


Request URL: dorsu.edu.ph
Request method: GET
Status code: 200 OK
Total number of requests: 79
Total data transferred: 1.4MB
Page loading time: 18.13 seconds
Throttling: Slow 4G
Example file: Website-1260-x-630-px-86.png
File size: 859 kB

I used the Network tab in Chrome DevTools to inspect the requests made by the DOrSU website. I enabled Disable cache and reloaded the page to observe how the browser communicates with the web server.

screenshots/b3-network.png

## B4 – Reflection

Through this activity, I learned how to use Chrome DevTools to inspect a website and understand how it works behind the scenes. I discovered that websites are made up of different HTML elements, CSS styles, and network requests. I also learned that I can temporarily change the appearance of a webpage using DevTools without changing its original files.

At first, I found some of the tools confusing because there were many options and details to explore. However, as I followed the steps, I became more familiar with the Elements, Styles, and Network panels. This activity helped me understand how browsers communicate with web servers and how developers can use DevTools to find and fix website problems. 


