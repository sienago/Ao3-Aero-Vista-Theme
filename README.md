# Ao3 Aero Theme
Ao3 theme inspired by aero/vista elements.

## Check it out!

### Green
![Light Green Theme](img/green_light.png)

### Cyan
![Light Green Theme](img/cyan_light.png)

### Blue
![Light Blue Theme](img/blue_light.png)
![Dark Blue Theme](img/blue_dark.png)

### Pink
![Light Pink Theme](img/pink_light.png)

### Red
![Light Red Theme](img/red_light.png)

### Black
![Black Theme](img/black_dark.png)
Black

> I plan on adding more hopefully soon tssss

---

## How to add?

> [!TIP]
> This will definitely work better on desktop


1. Scroll to the top of this repository! 

2. Make your way into the **CSS_Files** directory/folder.

3. Copy the CSS file in the color and light/dark mode you desire.

4. Go to [Ao3](https://archiveofourown.org/)

4. Navigate to **My Dashboard**

5. Navigate to **Skins**

6. Select **Create Site Skin**

7. Give it a unique title

8. Copy the entire CSS file as text into the CSS box

9. Scroll down to Actions and click **Submit** (it might take a second or two to load)

10. You should get a *"Skin was successfully created."* at the top of the page

11. Click on **My Site Skins**

12. The skin you just created should be at the top click on **Use**

13. Enjoy!

----

## Additional things and such

> [!CAUTION]
> I created this skin so it would be readable both on Mobile and on Desktop for **MY** devices.
> This means that it may not look as good on your device.
> I did not test this on Safari at all and CSS skins tend to act up on that browser so beware.

### Colors

I tried to place all the colors at the top so that they could be edited easily.

If you want to modify the colors just change the variables inside:

``` css
html {
    ...
}

body {
    ...
}
```

Using some IDE like VSCode that shows the colors you are using 

### Font Size

To modify the font size inside the work body. Look up the snippet below and change `font-size: 14px` to the desired size.
 
``` css
#outer #inner #main #workskin .userstuff,
#outer #inner #main #workskin .userstuff p,
#outer #inner #main #chapters .userstuff,
#outer #inner #main #chapters .userstuff p {
  font-size: 14px;
  line-height: 1.75;
}
```


### Backgrounds

Background images were obtained from the [Frutiger Aero Archive](https://frutigeraeroarchive.org/wallpapers).


You can modify the background image by looking up for the snippet below and inserting the URL link you desire.

``` css
body::before {
  background-image: linear-gradient(var(--ov-a), var(--ov-b)),
    url("INSERT URL LINK HERE");
}

/* Like this! */
body::before {
  background-image: linear-gradient(var(--ov-a), var(--ov-b)),
    url("https://frutigeraeroarchive.org/images/wallpapers/windows_vista/windows_vista_21.jpg");
}
```

### References

- Wallpapers: [Frutiger Aero Archive](https://frutigeraeroarchive.org/wallpapers)

- Ao3 logo: [Orb Generator](https://unlbslk.github.io/custom-orb-generator/)

- Additionally: 
    - https://fan.kingdra.net/ao3css/
    - https://frutigeraeroarchive.org/
    - https://gitgud.io/souris/aero-userchrome
    - And my goat [ocellaris designs](https://www.tumblr.com/ocellarisdesigns)

Feel free to modify and use the code however you like as long as you credit properly :D