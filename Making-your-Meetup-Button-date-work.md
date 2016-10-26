The Meetup button gets its date from your clubs Meetup site. This is how to set this up.

1. Ensure your logged into Meetup

2. Have "``clubInfo.yml``" file ready to be amended on your github fork.

3. click on the main search part at the top of the browser.
   This should show the full website address of your meetup club site.

   In this case its
   ``https://www.meetup.com/Amazing-Speaking-Club/events/234852311/``

   Your club name is what immediately follows the ``www.meetup.com/....``

   For this case the url name is  "``Amazing-Speaking-Club``"

4. Now go to 

   ``https://secure.meetup.com/meetup_api/console/?path=/:urlname/events``

   and enter your url name (in this example its  Amazing-Speaking-Club)

5. Set ‘page’ to ``1``

6. Set ‘only’ to ``time``

7. Now click >Show Responce

  You should get a signed URL

8. Now carefully copy the signed URL, this is unique for your club.

9. This meetup API needs to be pasted into "``clubInfo.yml``" next to "``meetupApi:``" and overwrites the one already their, for example   

``meetupApi : https://api.meetup.com/Amazing-Speaking-Club/events?photo-host=public&page=1&sig_id=155522042&only=time&sig=9235d30934d8d1de7af5c64931c6786adbb1f0d5``

10. Save your "``clubInfo.yml``"