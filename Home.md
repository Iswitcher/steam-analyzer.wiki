Welcome to the steam-analyzer wiki!

What this project is about? This is an attempt to replace a single-use only approach where I download steam data, parse it into google sheets and try to find patterns or potential new niches worth exploring.

This time I am looking to automate this process by producing a background solution which scrapes data regulary, stores historical data when possible and provides me with different reports on the current list of steam games and dlc's

I am fully aware about steamdb and other services like them, but using manual web-browsing isn't what I am exited about, not even taking into the consideration a looming survivor's paradox where I see only successfull projects and miss the insight on why the other projects failed.

To sum things up, here's the simplified roadmap on things to be done:

1. Go to Steam API and download whatever game info they have:
    - List of all games
    - All available game details
2. Enhance the dataset by downloading other essintials
    - User-defined tags
    - Current review count (positive and negative)
    - Prices and discounts in different currencies
3. Make the downloader and db structure to support historical data
4. Create separate space to store manually imported sale figures and ownership info from news and other sources
5. Create peeking mechanism to selectively sync datapoints from steamdb / vginsights for calibrations
6. Implement basic math:
    - Owner estimations
    - Revenue estimations
    - Retention
7. Implement data clusterisation
    - Unify regional developer/publisher studios under main company
    - Unify similar tags / genres / categories
8. Create basic views for most common research cases
9. Add .csv export for created views
10. Test the solutions for typical user stories
    - Single title research: sale figures, ownership/online charts and competitors
    - Niche finder: cross-match 2/3/4 user tags, look for relevance and ease of entry
11. Long-term plan: expert system to calibrate math-related data based on imported verified datapoints
12. Set up concurrent reports (email)
13. Future? 

Note that roadmap would be elaborated further in relevant wiki pages