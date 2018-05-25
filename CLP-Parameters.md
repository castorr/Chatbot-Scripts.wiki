## New Parameters #

> $weather(LOCATION) 
- Shows the weather for the location  
***
> $followage(USERNAME) 
- Shows how long the user have been following your channel  
***
> $followdate(USERNAME) 
- shows what date the user followed your channel  
***
> $avatar(USERNAME) 
- Returns a link to the users twitch avatar in 300x300 pixels  
***
> $viewers 
- Shows the current amount of viewers for your channel  
***
> $views 
- Shows the total amount of views your channel has  
***
> $subemotes 
- Shows all the sub emotes for your channel  
***
> $bttvemotes 
- Shows all the BTTV emotes you got in the channel  
***
> $ffzemotes 
- Shows all the FFZ emotes you got in the channel  
***
> $latestyt 
- Links your latest YouTube video  
***
> $latesttweet 
- Your latest tweet - uses the settings set in the UI  
***
> $age 
- Shows the time of creation for the twitch account specified, if no target is picked it check users  
***
> $ctt 
- returns click to tweet link that's set using $setctt  
***
> $setctt 
- set the click to tweet message  
***
> $sessionfollows 
- Show amount of follows for current session  
***
> $lastfollow 
- Returns name of last follower  
***
> $torand 
- Returns target and random user if no target is present  
***
> $sound(FILE.FORMAT) 
- Plays the sound, file must be name.fileformat and be placed in the sounds folder. Example: $sound(Test.mp3)  
***
> $gif(LINK,DURATION) 
- Shows the gif linked in the index.html for <DURATION> seconds  
***

## Modified Parameters 
> $ctarget  
- Works like the built in $target but ignoring @ in front of name  
***
> $ctime 
- Like $time but using the format set in the UI  
***
> $cdate 
- Like $date but using the format set in the UI  
***
> $cranduser 
- Like $randuser but allows for exclusions, added in the UI  
***

## Nightbot Parameters 
$(user)  
$(touser)  
$(query)  
$(querystring)  
$(weather LOCATION)  
$(urlfetch API)  
$(time TIMEZONE)  

## StreamElements Parameters 
${user}  
${user.name}  
${user.points}  
${user.points_rank}  
${user.time_online}  
${user.time_online_rank}  
${sender}  
${source}  
${title}  
${status}  
${game}  
${pointsname}  
${channel}  
${channel.viewers}  
${channel.views}  
${channel.followers}  
${channel.subs}  
${random.chatter}  
${uptime}  

## Deepbot Parameters
@user@  
@viewers@  
@time@  
@time24@  
@title@  
@pointsname@  
@target@  
@pointstolevelup@  
@randomuser@  
@points@  
@intpoints@  
@hrstolevelup@  
@hours@  
@getcounter@  
@game@  
@followers@    
@counter@  
@followdate@  
@subs@  
@customapi@  

## Phantombot Parameters 
(sender)  
(@sender)  
(touser)  
(pointtouser)  
(currenttime)  
(#)  
(1) - (9)  
(random)  
(pointname)  
(uptime)  
(game)  
(status)  
(viewers)  
(follows)  
(count)  
(senderrank)  
(readfile FILEPATH/FILE.txt)  
(readfilerand FILEPATH/FILE.txt)  
(echo)  
(titleinfo)  
(gameinfo)  
(channelname)  
(subscribers)  
(age)  

## Wizebot Parameters
$(channel_name)  
$(random_viewer)  
$random(min,max)  
$(current_game)  
$(current_viewers)  
$(todayFollow)  
$(last_follow_name)  
$(session_followers)  
$(follow_count)  
$(sub_count)  
