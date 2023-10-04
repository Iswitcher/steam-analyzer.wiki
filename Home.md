Welcome to the steam-analyzer wiki!

What this project is about? This is an attempt to replace a single-use only approach where I download steam data, parse it into google sheets and try to find patterns or potential new niches worth exploring.

This time I am looking to automate this process by producing a background solution which scrapes data regulary, stores historical data when possible and provides me with different reports on the current list of steam games and dlc's

I am fully aware about steamdb and other services like them, but using manual web-browsing isn't what I am exited about, not even taking into the consideration a looming survivor's paradox where I see only successfull projects and miss the insight on why the other projects failed.

To sum things up, here's the simplified roadmap on things to be done:
1. Download and update list of all steam games, dlc's and their data straight from store.steampowered.com
    - with storing historical data
    - with downloading extra info, such as price in different currencies, online stats, etc.
    - with additional data from web store pages, not presented in API, such as reviews, user tags, etc.
2. Peek into already treaded routes and guides on how to calculate or extrapolate additional data (steamdb, steamspy, you name it)
3. Transform and import data into db for further analysis
4. Math, math, math (tbd)
5. set up a regular passive updater of source data
6. set up regular reports

Note that each step in the roadmap would be described in relevant wiki page