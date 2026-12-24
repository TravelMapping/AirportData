# Airport Mapping (updated 2026-12-23)

TM Airports is found here: https://airport.travelmapping.net/AirportData/air/web/index.html

<img align="left" width="150" src="https://travelmapping.github.io/AirportData/images/slc.jpg"> The current output is simple: symbols at airports worldwide that show a user's visits to that airport. Users who have departed an airport will see a green upward-pointing triangle, and users who have arrived at an airport will see one in red pointing downward. Airports where users experienced a layover (with or without a plane change) appear as a blue circle surrounding the triangles.

## How to create a map

Maps are generated from "alist" files submitted via GitHub or emailed to <code>travmap@teresco.org</code>. The filename should be [username].alist. In the file, user data should use the following format:

[IATA Airport Code] [N] [N]* [N]*

*the third and fourth fields are optional.

N can be any of the following codes: A (for arrival), D (for departure), L (for layover), or X (for any visit to the airport outside the secure area, e.g. to tour the facility or to pick up a traveler).

**Example file lines:**

| Code       | Meaning                                                             |
|------------|---------------------------------------------------------------------|
| `ATL A D L`| User arrived at and departed from Atlanta, and had a layover there. |
| `LAX A D`  | User arrived at and departed from Los Angeles.                      |
| `ORD L`    | User had a layover at Chicago O'Hare, but no arrival or departure.  |
| `FFO X`    | User toured Wright-Patterson AFB but did not fly.                   |

Each airport should be on a separate line. X is used only when the user has not visited the airport as a traveler. The order of the A, D, and L does not matter. The file should be submitted via a GitHub pull request, currently to TravelMapping/AirportData/air/data (email submissions will be available soon but are not currently supported). Once the file is merged, the airport data is processed automatically; the public site updates on its own schedule.

If you have visited an airport not currently included in the project, please put it in your alist anyway. When your alist is processed, missing codes found in OurAirports are added automatically to the airport database. Codes not found there are recorded in `air/data/unknown_codes.txt` and retried daily; other recognized airports are still processed. There's never a need to edit the database manually.

When you receive a notification that your alist has been pulled in, expect to see your updated map on Airport Mapping at the next :15 past the hour.

## Viewing and interacting with the map

The user's airport map will appear at [https://tmairports.teresco.org/AirportData/air/web/user.html?user](https://airport.travelmapping.net/AirportData/air/web/user.html?user=)=[username]. A list of all users can be found via the link at the top of that page, or at https://tmairports.teresco.org/AirportData/air/web/user.html (without the user parameter).

Clicking on the icon will identify the airport with a popup message. The popup will include a link to that airport's page, which includes a list of all users who have visited that airport.

The map of all airports currently included is located at https://tmairports.teresco.org/AirportData/air/web/airports.html. This page provides a locator map for all airports (color-coded by number of visitors) and a table with the same information.

## Known issues

* Many airports are missing. So far only airports visited by at least one user have been added.
* Airport placement is inconsistent. Some icons are centered on runways, some on terminals, and some at other positions on airport property. Many locations were automatically generated using Copilot or other AI.

## Future plans

* The map currently shows any airports requested by users. This may become difficult to maintain. A decision will need to be reached regarding which airports should be included. Public airports with scheduled commercial flights are the main scope for the project, but "public", "scheduled", and "commercial" may need to be clarified.
* Other information (such as city and state) may be added to the data identifying airports.

## Updating your alist with a pull request

Make each update on a separate branch, not on the master branch of your fork. The airport-processing GitHub Actions workflow runs on pushes to a branch named master in a fork as well as in this repository. It can commit generated JSON files to your fork, causing them to appear in your pull request. Merging or syncing changes to a fork’s master can trigger it too.

To update your file on GitHub:

Fork TravelMapping/AirportData if you haven’t already.
Open air/data/[username].alist on GitHub and edit it. If this is your first submission, create that file instead.
When committing the changes, choose to create a new branch rather than committing to master.
Open a pull request from that branch to TravelMapping/AirportData:master. Check the Files changed tab: it should contain only your .alist file.

For experienced Git users, a typical local workflow is:

```sh
# In your clone of your fork, where origin points to your fork:
git fetch https://github.com/TravelMapping/AirportData.git master
git switch -c update-my-alist FETCH_HEAD
# Edit air/data/[username].alist, then:
git add air/data/[username].alist
git commit -m "Update my airport list"
git push -u origin update-my-alist
```

Then open a pull request from your fork’s update-my-alist branch to TravelMapping/AirportData:master. Choose a new branch name for each update. You do not need to generate or commit JSON files; processing happens after the pull request is merged.

If a pull request already includes generated files, start a new branch from the latest TravelMapping/AirportData:master, apply only your .alist changes to it, and open a replacement pull request. Check that the replacement contains only your file before closing the original.
