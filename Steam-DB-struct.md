Here are listed all database tables. 

All data for these tables is imported either from downloaded jsons or is imported directly via web API.

These tables store actual and historical data and are primarily used for views and analytical functions.

# CRUD rules
1. We do NOT use SQL Delete unless its required for manual fixing (e.g. fuckups)
2. We use SQL Update only, and ONLY for "closing the old record", thus deeming the record obsolete
    - Record is deemed obsolete when any attribute of same imported object does not match the record in the corresponding table.
    - We don't claim the table record obsolete when any attribute of the object has no reference to table column
3. We use SQL Create each time we need to add new record from json or other API's
4. We use SQL Read however we like, wherever we like, no restrictions apply

# Global fields
Each table with data MUST have following attributes.
All following tables will omit the definition of these fields, but each table would have them.

| Name | Type | Description |
| ------------- | ------------- | ------------- |
| hash | TEXT | MD5 hash of the object we import. To get the hash - we hash the whole imported object. Thus we can theoretically find all records, added to this table on a single import procedure |
| start_date | DATE | Date when record was added to DB. If server is decentralized - use the global UTC date |
| end_date | DATE | Date when record was deemed obsolete (when a new record about same object is added) |

# Tables
The main bulk of data to maintain and update via API. All following analytical magic is done by working on this dataset.

## all_apps
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id | NUMBER | AppId of app in steam, be that a game, dlc, or whatever lunacy they practice |
| app_type | TEXT | Type of an app. For the list of types see [app_types](#app_types) |
| is_free | TEXT | Is the game f2p or p2p |
| app_name | TEXT | Name of the app |
| is_windows | TEXT | Is the game for Windows |
| is_linux | TEXT | Is the game for Linux |
| is_ios | TEXT | Is the game for IOS |

## app_release_info
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| is_coming_soon | TEXT | Flag "coming soon" for unreleased games |
| release_date_raw | TEXT | Original string 'date' |
| release_date | DATE | Parsed date value (whenever we can't determine the month/day - we assume its 1st |

## app_categories
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| category_id  | NUMBER  |  |

## app_genres
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| genre_id  | NUMBER  |  |

## app_tags
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| tag_id  | NUMBER  |  |

## developers
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| company_id | NUMBER  |  |

## publishers
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| company_id | NUMBER  |  |

## app_prices
If a game/dlc/whatever have a direct buy price - it should be here. Bundle/edition prices goes to other place 
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_id  | NUMBER  |  |
| currency | TEXT | ISO-3 curency code |
| price_initial | NUMBER | Initial price from API (..cents?) |
| price_final | NUMBER | Current price from API (..cents?) |
| discount | NUMBER | Current discount value in percents (0-100) |
| price_initial_f | NUMBER | Formatted initial price from API (..cents?) |
| price_final_f | NUMBER | Formatted current price from API (..cents?) |

***
# Enums
Steam data is 'sometimes' unorganized. To ease the access we dedicade some tables to work as enums, listing the recurring objects in others tables and assigning ids to them 

## app_types
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| app_type_id | NUMBER | Id of an app type. Steam does not have one, we assign our own, incrementally |
| app_type | TEXT | type of an app: game, dlc, etc. |

## app_categories
Premade by Steam list of categories, publishers use to define the app in store
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| category_id | NUMBER  | comes from API |
| category_name | NUMBER  | comes from API |

## app_genres
Premade by Steam list of genres, publishers use to define the app in store
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| genre_id | NUMBER  | comes from API |
| genre_name | NUMBER  | comes from API |

## app_tags
User-defined tags, describing a product
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| tag_id | NUMBER  | Incremental id of the tag |
| tag_name | NUMBER  | comes from API |

## companies
Whenever we deal with a new record of developer/publisher - we add him to the list of companies.
We do this do 
| Name | Type | Description |
| ------------- | ------------- | ------------- |
| company_id | NUMBER | Incremental id of the company in db |
| company_name | TEXT | Original publisher/developer name from API |
