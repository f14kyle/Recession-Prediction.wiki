# [04/10/2016] JW email to KT

Dude super interesting. 2012 is not considered a recession? Looks like our expansion phase is going to expire very soon

I would change the background a little, you can do this one liner to get a white background instead of grey, and also make the font size a little larger

 + theme_bw(base_size = 16) 

Then I would alter the alpha of the red bars to make them lighter and easier to see through. You can even make it a function of the width of the bar to signify smaller recessions like in 1949

Then I'd make the max height and min height of the bars equal to the max and min of the DJI during that time window

For me I was also looking at what happens between red bars - are there downward movements that are not categorized as a recession? For that you can try to use geom_smooth() on the time series itself like geom_line() + geom_smooth() which will make it easier to see

# [04/10/2016] KT reply to JW

Thanks for the comments!  Going to use this opportunity to use Git!  

Interesting . . . I wonder why 2012 is not considered a recession.  I pulled all this stuff from Wikipedia.  2009 is the last entry on the page.  

(1) In regards to adjusting the max and min height--are you saying to just cut out all the graphical data that pertains to stuff outside the 1945 to 2001 period?  Actually, what I want to achieve is to inform the current state of the market.  I want to have a rough idea of how long expansions and recessions are today.  I calculated the average from 1945 to 2001 simply because when I looked this stuff up, it appeared that people consider that time period some kind of post-war boom, and that market trends after 2001 are slightly different because the world changed big-time.  

(2) If I wanted to arrive a slightly more meaningful idea of how long expansions and recessions are today, how do you think I could approach this?  If I think the underpinnings of the market lie in the "state of the world, should I just throw out all data before 2001?  

(3) Also, clearly, there are small dips in the market (and large ones like in 2012 and 2015) that Wikipedia does not talk about.  Is there a more technical definition for what a recession is that would be more complete?  This is what Investopedia says: "The technical indicator of a recession is two consecutive quarters of negativeeconomic growth as measured by a country's gross domestic product (GDP); although the National Bureau of Economic Research (NBER)does not necessarily need to see this occur to call a recession."

(4) How much is too much?  I feel that too much analysis is stupid because all I want is a rough idea for how long expansions and recessions are.  Getting down to the fidelity of a day may not only be too much effort, but clearly irrelevant. 

(5) Perhaps this is when confidence intervals becomes a more useful way to describe what I want to answer?
