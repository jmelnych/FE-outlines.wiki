# Cookies, localStorage, sessionStorage

LocalStorage, sessionStorage, and cookies are all client storage solutions.
![comparison](cls.jpg)

## Cookies
* send from the browser with each request
* can take up to 4kb space (for each domen)
* can expire
* shared among the same domain tabs

As all cookies valid for a page are sent from the browser to the server for every request to the same domain 
- for this reason, cookies should not be used to store large amounts of information. 

## LocalStorage
* lives there until js or user deletes it
* can take up to 5mb space (for each domen)
* shared among the same domain tabs

## SessionStorage
* not shared among the same domain tabs
* is only available for the duration of the browser session (is deleted when the tab or window is closed)
* takes same amount as ls
