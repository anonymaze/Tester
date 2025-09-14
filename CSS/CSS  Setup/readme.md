set up of css - repitition steps
html file
css file
and write their boilerplate code
link both of them

Must know css -
width and height
color & bg color
units - px % vw vh em rem
max-width and max-height
font-family
font-size
line-height
text-align
padding
margin
border
display
position
background
flex
pseudo-elements
pseudo-classes

animation
media queries

div = box
jaha bhi ek se jaada elements dikhe waha div hai
jaha bhi rectangular shape dikhe waha bhi div hai

box banao and usey red karo
div banaie html mein
div ko w h dijiye css mein
bacolor red

<div></div>
div{

}
<div class="a"></div>
.a{

}
<div id="a"></div>
#a{

}

units - px % vw Vh em rem
px=>vw  we use pixels (px) rarely in most cases

% humesha parent se value leta hai
vw and vh screen se value lete hai

em depend karta hai us element ke font size par, aur ye agar parent ko
dete hai to children par bhi apply hota hai
matlab kuchh aisa:
conside kariye ek element hai jiske paas 16px font size hai to lem ki
value 16px hogi aur agar font size change kiya to uske response mein em
ki value bhi badhegi
#test {
font-size: 18px;
width: 20em;
height: 20em;
background-color: red;
}
___________________________
html{
font-size: 50px;
}
#test{
font-size: 150px;
width: 2rem;
height: 2rem;
background-color: red;
}

display 
block - puri space leta hai and agal bagal kisi ko anne nhi deta hai
inline - allow karta hai other blocks ko agal bagal mai aane ka but height and width ko change nhi kar sakte
inline block - allow karta hai karta hai other block ko agal bagal mai aane ka but height and width change kar sakte hai

pseudo-elements
: : before
: : after
: : first-line
: : first-letter
: : selection
pseudo-classes
: hover
: active
: focus
: nth-child(n)

Colors
Color Names : red, green
Hexadecimal Notation : #
RGB Functional Notation : rgb
RGBA Functional Notation : rgba

aisa samjho humaari screen mainly teen colors dikha sakti hai,
kehne ka matlab hai screen bani khoob saari leds se and har led
teen color dikha skti hai and unka combination bhi
css mein har color ki min value 0 hai and maximum 255 hai
r - 255
g - 255
b - 255
teeno full - white
teeno low - black

