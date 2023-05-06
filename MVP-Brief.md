## Problem Statement
Customers in the Washington DC area are increasingly frustrated with the lack of transparency and inconsistent application of service charges at bars and restaurants. These charges, which were initially implemented during the pandemic to support the restaurant industry, are often unclear in purpose, poorly advertised, and difficult to calculate. As a result, customers are facing unexpected expenses and growing distrust in the industry, especially as more establishments adopt service fees to [offset the phase-out of the tip credit](https://www.restaurantbusinessonline.com/workforce/service-fees-are-about-go-big-time-washington-dc).
## Product Vision/Overview
The Chrome extension will empower customers with easily accessible and transparent information about service charges at bars and restaurants in the Washington DC area. By displaying clear fee information when browsing a restaurant's website and in Google Search results, our extension will provide customers with the knowledge they need to make informed decisions, eliminating the surprise element at the end of their dining experience. This transparency will promote greater satisfaction and trust between customers and restaurants, fostering a more positive dining environment for all parties involved.
## MVP
### Approach
1. Data Collection
* Use the[ r/WashingtonDC's Restaurant Service Charge Tracker](https://www.reddit.com/r/washingtondc/comments/10547wd/restaurant_service_charge_tracker/) (created by u/SchrodingersCatfight) as a starting point for data.
* Clean and preprocess the data (e.g., remove duplicates, fix formatting errors).
2. Data Structuring
* Organize the cleaned data in a structured format that can be easily referenced by the Chrome extension.
* Store the structured data in a new Google Sheet spreadsheet.
3. Chrome Extension Development
* Create a basic Chrome extension that interacts with the Google Sheet API.
* Enable the extension to pull necessary data from the Google Sheet spreadsheet.
* Display service charge information on the restaurant's website and Google Maps entry when the extension is active.
### Product Requirements
#### Display Service Charge Alert on Restaurant Websites
As a user, I want to see an alert when visiting a restaurant's website that may have a service charge, so that I can make informed decisions about where to dine.
* The extension should query a Google Sheet containing a list of restaurant websites that have a service charge.
* The extension should display an alert on the top-right corner of the page when a user visits a restaurant's website that may have a service charge.
* The alert should include a link to a resource explaining the service charge.
* The user should be able to close the alert by clicking an "X" button.
* Note: this should not be a pop-up, but an floating overlay on the website
* Use the font Proxima Nova, text color white, and box color #088F8F. Hyperlinked text should be white and underlined.
#### Display Service Charge Alert on Google Maps
As a user, I want to see an alert on Google Maps when I'm searching for or viewing a restaurant that may have a service charge, so that I can make informed decisions about where to dine.
* The extension should detect when a user is viewing a restaurant on Google Maps or searching for restaurants on Google Maps based on if the restaurant's website matches the list of restaurants that have a service charge.
* The extension should display an alert below the website button on the Google Maps page if the restaurant has a service charge.
* The alert should include a link to a resource explaining the service charge.
* The additional text should only appear when the href linking text "Website" within CSS class "ab_button" matches a website found in the Google Sheet tab titled "Database" in column C.
#### Pull Data from Google Sheets
As a product manager, I want the Chrome extension to access data from a Google Sheet, so that it can pull up-to-date information.
* The extension should pull necessary data from column C in the tab titled “database” in the defined Google Sheet spreadsheet.
* The Chrome extension should interact with the Google Sheet via the Google Sheet API.
* Cache Google Sheet Data
* As a user, I want the extension to cache the data from the Google Sheet, so that it doesn't query the API too frequently and stays within the API limits
* The extension should implement a caching mechanism that stores the list of websites with a service charge.
* The cache should expire every 12 hours.
* The extension should only query the Google Sheets API when the cache has expired.
#### MVP Won’t Haves
* The MVP will not pull any of the additional information from the data beyond the website URL.
* The message will only inform the user that the restaurant may have a service fee and direct them to the tracker spreadsheet