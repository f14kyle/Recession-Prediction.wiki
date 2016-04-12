# [04/10/2016] Email from Jeffrey Wong

Dude super interesting. 2012 is not considered a recession? Looks like our expansion phase is going to expire very soon

I would change the background a little, you can do this one liner to get a white background instead of grey, and also make the font size a little larger

 + theme_bw(base_size = 16) 

Then I would alter the alpha of the red bars to make them lighter and easier to see through. You can even make it a function of the width of the bar to signify smaller recessions like in 1949

Then I'd make the max height and min height of the bars equal to the max and min of the DJI during that time window

For me I was also looking at what happens between red bars - are there downward movements that are not categorized as a recession? For that you can try to use geom_smooth() on the time series itself like geom_line() + geom_smooth() which will make it easier to see

# [04/10/2016] Conversation with Yao Huang

Interchange the colors of the recession bars.

Include bond history to capture a more holistic view of the market.