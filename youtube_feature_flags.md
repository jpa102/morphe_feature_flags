> [!NOTE]
>
> some flags can also show up on the suggested versions of youtube. these may be only available for a certain amount of time
>
> sometimes, blocking certain flags causes other flags to appear with unseen functionalities
>
> in some versions, the flags can appear as inactive while active on newer versions, and vice versa. they can even be tied to your account
>
> **legend**:
> * `！` are unconfirmed flags
> * `$` are inactive flags
> * `？` are flags that only show up when blocking other flags
> * `×` are flags that only work when other flags are blocked
> * `゜` has a different behavior *(buggy a/b testing flag? a "dependency" of a flag? short-lived a/b testing flag? buggy when blocked? only god knows this)*
> * `<` are flags only available and working in *older* versions (has an effect if blocked or forced)
> * flags that are `styled` like this need to be active for the feature to work properly
> * [flag descriptions that are hyperlinked are found by other users](#)
>
> it's advised that you do not use settings like spoof app version or disable layout updates, as some flags are bound to the app version the server responds

***

# from 21.14.484

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45383916                | new swipeable cast device dialog popup (blocking this will fall back to the centered popup version)                                      | `゜`
| 45400535                | shows an opaque space at the top of the video player in watch page (camera cutout spacing?)                                              | `゜`      

# from 21.19.280 beta

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45376186                | ambient mode for video player (flag only appears when you visit the watch page)                                                          | 
| 45714755                | makes use of some gray colored icons in some places (block the flag)                                                                     | 
| 45680009                | new right and left page navigation transitions                                                                                           | `゜`
| 45701806                | a continuation of right and left page navigation transitions (a bit "choppy" when this is blocked, like a dependency?)                   | `゜`

# from 21.23.481 beta

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45748489                | smaller compact flyout menu (seen in home feed via 3-dots menu button)                                                                   | 
| 45753913                | a sorta dependency of 45748489, except this breaks it and makes the flyout's background transparent                                      | `゜`

# from 21.36.45-SECONDARY

| numeric flag                           | description                                                                                                                              | legend markers
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45698813                               | seekbar disappears if blocked when "Restore old player button style" is enabled                                                          | 
| 45621960                               | increased top and bottom padding of bottom navigation bar                                                                                | `$`
| 45624413                               | long press a bottom navigation button to quickly navigate to that page                                                                   | `$`
| 45625289                               | THIS WILL CRASH THE APP WHEN SWITCHING TO PAGES LIKE SEARCH, SUBSCRIPTIONS, NOTIFICATIONS, LIBRARY, AND OTHERS                           | `$`
| 45642407                               | some color-coded debug popup about "flash call time"                                                                                     | `$`
| 45630927, 45631257, 45632194, 45647369 | translucent blur effect at the bottom navigation bar, originally enabled for capable devices                                             | `$` `゜`
| 45685200                               | cat icons everywhere                                                                                                                     | `$`
| 45708621                               | THIS WILL CRASH THE APP IMMEDIATELY                                                                                                      | `$`
| 45764742                               | display shorts from grid formation to one huge vertical list                                                                             | `$` `？`
| 45782412                               | "You" navigation button multiple profiles animation on startup                                                                           | `$`
| 45787913                               | white colored seekbar on shorts player                                                                                                   | 
| 45788981                               | THIS WILL FREEZE THE APP                                                                                                                 | `$` `×`
| 45798295                               | causes the feed to not display anything (videos, shorts, etc...)                                                                         | `$` `×`
| 45830793                               | apply new font for navigation bar button labels                                                                                          | `$` `゜`

# from 21.41.525 (SECONDARY / EXTENDED)

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45848341                | [mute button in the video player watch page](https://github.com/MorpheApp/morphe-patches/issues/2277#issuecomment-6154840840)            | 

# from 21.42.243

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45768382                | [seeking pill head in player with skipped duration time inside](https://github.com/MorpheApp/morphe-patches/issues/3938)                 | 
| 45817650                | colored gradient effect inside "You / Library" page (like in YT Music)                                                                   | `゜`

# from 21.47.483

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45787901                | remove the native seekbar thumbnail in the shorts player from view                                                                       | 
| 45801619                | adjust the new category bar by moving it to the left by few pixels                                                                       | 
| 45813220                | hide the toolbar but not the home filter / category bar when scrolling                                                                   | 
| 45812608                | hide the toolbar and home filter / category bar together when scrolling                                                                  | 
| 45817013                | THIS WILL CRASH THE APP (java.lang.StackOverflowError)                                                                                   | `$`
| 1073815721              | pill design for the new home category bar (block it for the red underline version)                                                       | 
| 1073881260              | red tint glow at the selected pill in the new home filter / category bar                                                                 | 

# from 21.50.524

| numeric flag            | description                                                                                                                              | legend markers
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------
| 45819518                | apply new title heading font in pages (home, library, settings, etc...)                                                                  | 
| 45865753                | apply new title heading font in settings (blocking 45819518 also makes blocking this flag pointless)                                     | 
