## Services Used

* Mailgun
It is used to contact a user with the help of email. We are using its API.
MAIL_FROM: 'example@reply.com'
MAIL_REPLY_TO: 'example@reply.com'
MAIL_API_KEY: 'api key'
MAILGUN_DOMAIN: 'domain

* Cloudflare
We used it for picking up the IP address from where the user logins and centers the map according to that location.
Using GeoCoder gem we can geocode the latitude and longitude of the user picked up from the Cloudflare.

* Mapbox GL JS
> Used for map loading based on their location, but we used style of locationIQ.
> Used this API's events to make the map dynamic.

* LocationIQ
 LocationIQ provides beautiful and customizable map tiles to visualize location data on your websites and apps.
We used it for reverse GeoCoding
> If we pass lat and long we get location
> If we give location we get lat and long



## Labels
### How Labelling Works?
There are many labels that are made to check the progress of the task or they tell the current status
1. Bug
2. UX-UI Front End
3. WIP
4. PR ready
5. enhancement
6. new feature
7. ready for review
8. priority major
9. help required

