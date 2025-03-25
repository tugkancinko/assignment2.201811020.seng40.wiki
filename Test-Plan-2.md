# EmoTagger Test Plan


--- Page 1 ---

CANKAYA UNIVERSITY
COMPUTER ENGINEERING DEPARTMENT
CENG 407
2024-2025 TEST PLAN

EmoTagger- A Community Driven Emotion Annotation Tool

Kiibra Begiim Ules 201611059
Hamza Basil Waheed 201911500
Samed Tugkan Cinko 201811020
Selin Uzunoglu 202011041
Serhat Yildiz 202211404

Taha Emre KARATAS 202011025


--- Page 2 ---

Table of Contents

1. INTRODUCTION. ........ 0.0.0 ccc cc cece ccc ence eee e eee e ee ea eee ea ea eee ease aes
1.1 Version Control ...

1.3 SCOPE 20... eee cece cece cence nent ee enenee eee eee eee eneeeeenes 2

4. ITEM PASS/FAIL CRITERIA ............ ccc cece ccc ee ence ee ene ene ene ene eneeeeeenees 3
4.1 Exit Criteria

5. REFERENCES............ 0.00 ccc ccc cece cece e eee ee eee nena teens teenies 3

6. TEST DESIGN SPECIFICATIONS ..............ccceccccec ec enene eee eeeeaeneeeene 4
6.1 Gamification System.......... 60... cece cece cee ec eee eee eee nent eneaenenenens 4

6.1.1 Subfeatures to be tested

6.1.2 Test Cases 2.0.0... cece ccc cece eee e eee ene eee ne cent eee e eens eee neenaeees 4

6.2 Form Validation .....................
6.2.1 Subfeatures to be tested
6.2.2 Test CaSeS 2.00... c cece cece cece eee eect ence cent ee ee eens ene eee neenaeees

6.3 Graphical User Interface (GUI)............... .e cece cece ec ee ee ee ee ee teen teens 5
6.3.1 Subfeatures to be tested .............c cece ccc e cece scene esse eeeeaenees 5
6.3.2 Test CaSes 2.0.0... ccc c cece cece eee cece eee tent eee eee ene eeeneenaeees 6



--- Page 3 ---

1. INTRODUCTION

1.1 Version Control

Version Description of Changes Date

1.0 First Version March 2025

1.2 Overview

This document defines the test plan for the EmoTagger web application. The project is a
crowdsourced emotion tagging platform that allows users to listen to music and tag the
emotions they experience. It includes a gamified interface, community engagement features,
and an analytics dashboard for data tracking.

1.3 Scope

This test plan includes the testing scope, test strategy, design specifications, pass/fail
criteria, detailed test cases, and schedule for GUI, admin panel, user interaction
forms, and feedback system.

1.4 Terminology

Acronym Definition

GUI Graphical User Interface
ADM Admin Dashboard
FORM Form Validation

2. FEATURES TO BE TESTED
e Graphical User Interface (GUI)

e Emotion Annotation Module


--- Page 4 ---

e Gamification System

e Admin Dashboard

e Form Validation

e Music Player Controls
e Multi-language Support

e Navigation Bar

3. FEATURES NOT TO BE TESTED

e External API for music recommendation (handled by third-party)

e Payment or donation-related systems (not included in current scope)

4. ITEM PASS/FAIL CRITERIA

A test case is considered passed if the actual output matches the expected output
under the given test conditions. It is failed if any mismatch, error, or unexpected
behavior is observed.

4.1 Exit Criteria
e 100% of the test cases are executed
e 95% of the test cases passed

e All high and medium priority test cases passed

5. REFERENCES
e EmoTagger_SRS_V1.0, February 2025

e EmoTagger SDD_V1.0, February 2025


--- Page 5 ---

6. TEST DESIGN SPECIFICATIONS
6.1 Gamification System
6.1.1 Subfeatures to be Tested
e Earn Points for Tagging (GAM.POINTS)
e Unlock Badges (GAM.BADGES)
e Display Leaderboard (GAM.LBD)

6.1.2 Test Cases

S 5
TCID Requirement Priority cenar to
Description
User tags 1 song,
GAM.POINTS.01 Tag Counting High verify point
increment
Badge After tagging 10
GAM.BADGES.01 . Medium songs, badge
Unlocking .
appears on profile
Leaderboard
GAM.LBD.01 Leaderboard Medium shows user’s rank
Display

after tagging

6.2 Form Validation

6.2.1 Subfeatures to be Tested
e Registration Form (FORM.REG)
e Login Form (FORM.LOGIN)

e Empty and Invalid Fields (FORM.INVALID)



--- Page 6 ---

6.2.2 Test Cases

S :
TCID Requirement Priority cenar to
Description
Submit
. registration form
R d
FORM.REG.01 equire High with empty
Fields .
fields, error
messages appear
Email Format . Enter invalid
FORM.REG.02 Medium email, system
Check . .
rejects input
Try to login with
Ww d
FORM.LOGIN.O1 rong High wrong Password,
Credentials system displays
error
Prevent cick on submit
FORM.INVALID.01 Double Medium
. only sends one
Submit

request

6.3 Graphical User Interface (GUI)

6.3.1 Subfeatures to be Tested

¢ Start Tagging (GUILSTRT_BTN)

e Submit Emotion (GULSUB_BTN)

e View Profile (GUILPROF_BTN)

e Music Player Controls (GUILMUSIC_BTN)



--- Page 7 ---

e Language Switch (GUI.LLANG_BTN)

e Navigation Bar (GUI.NAV)

6.3.2 Test Cases

S
TCID Requirement Priority cenario
Description
Open
Start Taggi h lick
GULSTRT_BTN.01 art © ageing High omepage, CC
Page "Start Tagging"
button
Submit Select emotion
GUI.SUB_BTN.01 . High and click submit
Emotion Tag “4: .
while listening
Music Play, pause,
GUI.MUSIC_BTN.01 High skip, and return
Playback :
music controls
UI Switch between
GUI.LANG_BTN.01 oo. Medium English and
Localization :
Turkish
Click each nav
GULNAV.01 Navigation High bar item and
Function verify
redirection



--- Page 8 ---

6.4 Admin Panel

6.4.1 Subfeatures to be Tested
e User Management (ADM.USR)
e Export Data (ADM.EXPORT)
e View Statistics (ADM.STATS)

* Review Tag Logs (ADM.REV_TAGS)

6.4.2 Test Cases

S ;
TCID Requirement Priority cenario
Description
Deactivate Admin disables
ADM.USR.01 High user and test
Account . .
login fails
Click t
Export CSV 10K EXPOT
ADM.EXPORT.01 Data High and verify
downloaded file
Access
ADM STATS.01 View Tagging High analytics and
Stats confirm data
chart
Review Ta Admin filters
ADM.REV_TAGS.O1 Logs 8 Medium and views

historical tags



--- Page 9 ---

7. DETAILED TEST CASES
7.1 ADM.USR.01
e Purpose: Validate that the admin can deactivate a user account
e Requirements: Admin User Management
e Priority: High
e Estimated Time: 3 minutes
e Setup: Admin is logged in, test user is active
e Procedure:
1. Navigate to the User Management section
2. Select a user account
3. Click on 'Deactivate'
4. Attempt to log in with that user's credentials
e Expected Result: Login fails, user is marked as inactive
e Cleanup: Reactivate user if needed
7.2 GUILMUSIC_BTN.01
e Purpose: Verify music player buttons work correctly
e Requirements: Music Playback
e Priority: High
e Estimated Time: 3 minutes
e Setup: Song is ready to be played

e Procedure:


--- Page 10 ---

4.

Click 'Play' and verify audio starts

Click 'Pause' and verify audio stops

. Click 'Next' to skip song

Click 'Previous' to return to the previous song

Expected Result: Music controls respond accordingly

Cleanup: None

7.3 GUI.LLANG_BTN.01

Purpose: Confirm UI language changes dynamically

Requirements: Localization

Priority: Medium

Estimated Time: 2 minutes

Setup: User is logged in

Procedure:

1.

2.

3.

4.

Open settings or click on the language switcher icon
Select "Turkish'
Verify all UI elements are translated

Switch back to 'English'

Expected Result: UI updates immediately based on selected language

Cleanup: Leave interface in English

7.4 GAM.LBD.01

Purpose: Ensure leaderboard updates based on user activity

Requirements: Gamification - Leaderboard

Priority: Medium

Estimated Time: 3 minutes

Setup: Two or more users with different tag counts


--- Page 11 ---

e Procedure:
1. User A performs more tags than User B
2. Go to leaderboard page
e Expected Result: User A is ranked higher than User B
e Cleanup: None
7.5 GULSTRT_BIN.01

e Purpose: Verify that the tagging interface appears when 'Start Tagging’ is
clicked

e Requirements: GUI Functionality
e Priority: High
e Estimated Time: 2 minutes
e Dependencies: Homepage must load correctly
e Setup: User is logged in and on the homepage
e Procedure:
1. Click on the 'Start Tagging" button
2. Verify that the tagging panel appears
e Expected Result: Emotion tagging panel appears successfully
e Cleanup: Return to homepage
7.6 FORM.REG.O01
e Purpose: Validate that empty registration form returns proper errors
e Requirements: Form Validation
e Priority: High
e Estimated Time: 2 minutes
e Setup: Navigate to registration form

e Procedure:

10


--- Page 12 ---

1. Leave all fields blank
2. Click 'Register'
e Expected Result: Error messages displayed for all required fields
e Cleanup: Refresh form
7.7 GAM.BADGES.01
e Purpose: Verify badge is awarded after 10 emotion tags
e Requirements: Gamification System
e Priority: Medium
e Estimated Time: 5 minutes
e Dependencies: GAM.POINTS.01 must pass
e Setup: User account with less than 10 tags
e Procedure:
1. Perform emotion tagging on 10 songs
2. Navigate to user profile
e Expected Result: Badge for tagging 10 songs is displayed
e Cleanup: None
7.8 ADM.EXPORT.01
e Purpose: Verify admin can export data to CSV
e Requirements: Admin Export Module
e Priority: High
e Estimated Time: 3 minutes
e Setup: Login as admin
e Procedure:
1. Open Admin Dashboard

2. Click on 'Export CSV'

11


--- Page 13 ---

e Expected Result: File download is triggered

e Cleanup: Delete test file if needed

12
