This is a project about analyzing steam data. Thus, the following pipeline explains only the process of scraping steam data via steam or any other possible sources related with games, published in steam. Without further ado:
#step1
# Step 1: Get list of all Steam apps
Go to [SteamAppList](https://api.steampowered.com/ISteamApps/GetAppList/v2/) and store it as-is locally.

If previous versions of this list exist - delete them

# Step 2: Get Steam app details
Go to [SteamAppDetails](https://store.steampowered.com/api/appdetails?appids={app_id}): https://store.steampowered.com/api/appdetails?appids={app_id}

Where {app_id} - is the id of an app, retrieved from [SteamAppList](#step1)

And store the resulting json as-is locally.
If previous versions of this list exist - delete them.

# Step 3: Import Steam apps into DB
TBD