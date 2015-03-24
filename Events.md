# Event -> search

 $request = new FacebookRequest($session, 'GET', '/search?q=Gent&type=event&fields=id,name&since=1426546837&until=1427752837');

<pre>
Array
(
    [data] => Array
        (
            [0] => stdClass Object
                (
                    [id] => 865307290192319
                    [name] => Antwerp Mansion - FREE Comedy Night Ft Barbara Nice, Martin Hubum, Des Sharples, + Roland Gent MC
                    [start_time] => 2015-03-29T19:30:00+0100
                )

            [1] => stdClass Object
                (
                    [id] => 377332772445606
                    [name] => Okupa Praça Gentilândia - Bikescola + Slackline + AcroYoga + PicNic Coletivo + Contação de Historia + Rapp + Parkour + Feira + Oficinas
                    [start_time] => 2015-03-29T15:00:00-0300
                )

</pre>
>
# Event -> Attending
$requestAttending = new FacebookRequest($session, 'GET', '/' . $eventID . '/attending' );
<pre>
Array
(
    [data] => Array
        (
            [0] => stdClass Object
                (
                    [name] => Lucas Carvalho
                    [rsvp_status] => attending
                    [id] => 1380125858977872
                )

            [1] => stdClass Object
                (
                    [name] => Eliabe StreetPunk
                    [rsvp_status] => attending
                    [id] => 1391053227880828
                )
</pre>

# Event -> Details

 $requestPrivacy = new FacebookRequest($session, 'GET', '/' . $eventID);

<pre>
Array
(
    [description] => Dreams Facebook Friends Offer!!!

Say
"BRANDY" 
for FREE ENTRY for you and up to 5 guests!!

THIS OFFER IS VALID:
Tue March 24 - Dreams Poker - Great Prizes To Be Won
Wed March 25 - Lingerie Night - $15 Cocktails - $120 Moet Chandon Champagne Bottles
Thu  March 26 - Full Throttle Thursdays - 3 Song Lap Dance for Just $50 - $180 VIP Bottle Service*
Fri March 27 - Super Sexy Fridays
Sat March 28 - Party On Saturdays

* Dream Girls Parade Every Friday & Saturday Night at 1am.

Opening Hours:
Tuesday 7pm-1am
Wednesday & Thursday 7pm-3am
Friday & Saturday 7pm-5am

For Group Bookings Call Mike Jones on 0401 409 103
Dreams Gentlemen's Club
1 Elizabeth St, Melbourne, Australia.
    [end_time] => 2015-06-28T05:00:00+1000
    [is_date_only] => 
    [location] => Dreams Gentlemen's Club
    [name] => Dreams Facebook Friends Offer - Say "BRANDY" for FREE ENTRY
    [owner] => stdClass Object
        (
            [category] => Arts/entertainment/nightlife
            [category_list] => Array
                (
                    [0] => stdClass Object
                        (
                            [id] => 133436743388217
                            [name] => Arts & Entertainment
                        )

                    [1] => stdClass Object
                        (
                            [id] => 129417183848258
                            [name] => Just For Fun
                        )

                    [2] => stdClass Object
                        (
                            [id] => 127610667306994
                            [name] => Adult Education
                        )

                )

            [name] => Dreams Gentlemen's Club
            [id] => 204849332887548
        )

    [privacy] => OPEN
    [start_time] => 2015-03-24T19:00:00+1100
    [timezone] => Australia/Melbourne
    [updated_time] => 2015-03-23T08:30:09+0000
    [venue] => stdClass Object
        (
            [city] => Melbourne
            [country] => Australia
            [latitude] => -37.818033999859
            [longitude] => 144.96477072685
            [state] => VIC
            [street] => 1 Elizabeth Street
            [zip] => 3000
            [id] => 204849332887548
        )

    [id] => 453651654765741
)
</pre>