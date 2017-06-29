# A. Archiving and unarchiving projects

## 1. Non-SU access to archive/unarchive URL

**Objective:** Verify that a non-SU, including OAs, is not able to archive or unarchive projects via the archive/unarchive URL even if the user would have other permissions for those projects.

### Test data ###
- 1 SU
- 1 OA for org A
- 1 PM for projects X, Y, and Z of org A
- 1 DC for projects X, Y, and Z of org A
- 1 PU for projects X, Y, and Z of org A
- org A
- org B
- inactive project X (randomly public or private) of org A
- active public project Y of org A
- active private project Z of org A
- inactive public project V of org B
- active public project W of org B

### Test flow ###
1.  For each of (logged-out user, OA, PM, DC, PU) do the following:
    1.  Unless user is the logged-out user, log in as the target user.
    2.  Access the direct URL to archive project X. (This should result in an HTTP error, but this is not visible to Selenium.)
    3.  Unless user is the logged-out user, log out.
    4.  Log in as the SU.
    5.  Go to the project list page.
    6.  Check that project X is still inactive.
    7.  Log out.
    8.  Repeat steps 1–7 with the following changes:
        - In step 2, access the direct URL to *unarchive* project X instead of URL to archive project X.
    9.  Repeat steps 1–8 with the following changes:
        - Use project Y instead of project X.
        - In step 6, check that the project Y is *active* instead of inactive.
    10. Repeat steps 1–8 with the following changes:
        - Use project Z instead of project X.
        - In step 6, check that the project Z is *active* instead of inactive.
    11. Repeat steps 1–8 with the following changes:
        - Use project V instead of project X.
    12. Repeat steps 1–8 with the following changes:
        - Use project W instead of project X.
        - In step 6, check that the project W is *active* instead of inactive.

## 2. SU archive project

**Objective:** Verify that a SU is able to archive projects.

### Test data ###
- 1 SU
- 1 OA for org A
- 1 OA for org B
- org A
- org B
- inactive project W (randomly public or private) of org A
- active project X (randomly public or private) of org A
- inactive project Y (randomly public or private) of org B
- active project Z (randomly public or private) of org B

### Test flow ###

1.  For each of (W, X, Y, Z) do the following:
    1.  Log in as the SU.
    2.  If the target project is inactive:
        1.  Access the direct URL to archive the target project.
    3.  If the target project is active:
        1.  Go to the target project's overview page.
        2.  Click the ellipsis menu. **(Note: What's the ID or class?)**
        3.  Click the "Archive project" menu item. **(Note: Is there an ID or class? Or can we do positional access?)**
    4.  Go to the project list page.
    5.  Check that the target project is inactive.
    6.  Log out.
    7.  Log in as the OA of the org of the target project.
    8.  Go to the project list page.
    9.  Check that the target project is not listed.
    10. Go directly to the target project's URL.
    11. Check that a 404 page or archived project notice page is served. **(Note: What is the actual behavior?)** 
    12. Log out.

## 3. SU unarchive project

**Objective:** Verify that a SU is able to archive projects.

### Test data ###
- 1 SU
- 1 OA for org A
- 1 OA for org B
- org A
- org B
- inactive project W (randomly public or private) of org A
- active project X (randomly public or private) of org A
- inactive project Y (randomly public or private) of org B
- active project Z (randomly public or private) of org B

### Test flow ###

1.  For each of (W, X, Y, Z) do the following:
    1.  Log in as the SU.
    2.  If the target project is active:
        1.  Access the direct URL to unarchive the target project.
    3.  If the target project is inactive:
        1.  Go to the target project's overview page.
        2.  Click the ellipsis menu. **(Note: What's the ID or class?)**
        3.  Click the "Unarchive project" menu item. **(Note: Is there an ID or class? Or can we do positional access?)**
    4.  Go to the project list page.
    5.  Check that the target project is active.
    6.  Log out.
    7.  Log in as the OA of the org of the target project.
    8.  Go to the project list page.
    9.  Check that the target project is listed.
    10. Click the target project's row.
    11. Check that the project's overview page is displayed with the correct project name and description. 
    12. Log out.
