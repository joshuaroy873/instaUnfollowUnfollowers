# instaUnfollowUnfollowers
Repo containing .ipynb notebook that lists unfollowers for Instagram account

1. Download "Followers and following" by creating an export of the same from [link](https://accountscenter.instagram.com/info_and_permissions/) (make sure to select JSON export).

2. Unzip the export to `/followers_and_following`. Actually, the export would contain a folder with this name.

3. Go through `printUnfollowers.ipynb` to list unfollowers.

Bugs:
- Instagram seem to export IDs of users whose accounts are deleted. Many entries like these. Need to come up with a solution.