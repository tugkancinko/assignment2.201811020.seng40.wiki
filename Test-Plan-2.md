# EmoTagger – Test Plan (2024-2025)

**Çankaya University – Computer Engineering Department**  
**CENG 407**

**Team Members**  
- Kübra Begüm Üleş (201611059)  
- Hamza Basil Waheed (201911500)  
- Samed Tuğkan Çinko (201811020)  
- Selin Uzunoğlu (202011041)  
- Serhat Yıldız (202211404)  
- Taha Emre Karataş (202011025)

---

## Table of Contents
1. [Introduction](#1-introduction)  
2. [Features to be Tested](#2-features-to-be-tested)  
3. [Features Not to be Tested](#3-features-not-to-be-tested)  
4. [Item Pass/Fail Criteria](#4-item-passfail-criteria)  
5. [References](#5-references)  
6. [Test Design Specifications](#6-test-design-specifications)  
7. [Detailed Test Cases](#7-detailed-test-cases)

---

## 1. Introduction

………………………………………………………2 
 1.2 Overview ………………………………………………………2 
 1.3 Scope ………………………………………………………2 
 1.4 Terminology ………………………………………………………2

## 2. Features to be Tested

……………………………………………2

## 3. Features Not to be Tested

…………………………………………3

## 4. Item Pass/Fail Criteria

………………………………………………3 
 4.1 Exit Criteria ………………………………………………………3

## 5. References

………………………………………………………3

## 6. Test Design Specifications

…………………………………………4 
 6.1 Gamification System…………………………………………………4 
  6.1.1 Subfeatures to be tested ……………………………………………4 
  6.1.2 Test Cases ………………………………………………………4 
  
6.2 Form Validation ………………………………………………………4 
  6.2.1 Subfeatures to be tested …………………………………………4 
  6.2.2 Test Cases ………………………………………………………4 
6.3 Graphical User Interface (GUI)…………… ……………………………5 
  6.3.1 Subfeatures to be tested …………………………………………5 
  6.3.2 Test Cases ………………………………………………………6 
6.4 Admin Panel ………………………………………………………7 
  6.4.1 Subfeatures to be tested …………………………………………7 
  6.4.2 Test Cases ………………………………………………………7

## 7. Detailed Test Cases

…………………………………………8 
 
 
 
 
 


2 
 
 
1. INTRODUCTION 
1.1 Version Control 
Version 
Description of Changes 
Date 
1.0 
First Version 
March 2025 
 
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
Acronym 
Definition 
GUI 
Graphical User Interface 
ADM 
Admin Dashboard 
FORM 
Form Validation 
 
 
2. FEATURES TO BE TESTED 
• 
Graphical User Interface (GUI) 
• 
Emotion Annotation Module 


3 
 
• 
Gamification System 
• 
Admin Dashboard 
• 
Form Validation 
• 
Music Player Controls 
• 
Multi-language Support 
• 
Navigation Bar 
 
3. FEATURES NOT TO BE TESTED 
• 
External API for music recommendation (handled by third-party) 
• 
Payment or donation-related systems (not included in current scope) 
 
4. ITEM PASS/FAIL CRITERIA 
A test case is considered passed if the actual output matches the expected output 
under the given test conditions. It is failed if any mismatch, error, or unexpected 
behavior is observed. 
4.1 Exit Criteria 
• 
100% of the test cases are executed 
• 
95% of the test cases passed 
• 
All high and medium priority test cases passed 
 
5. REFERENCES 
• 
EmoTagger_SRS_V1.0, February 2025 
• 
EmoTagger_SDD_V1.0, February 2025 
 
 


4 
 
 
 
6. TEST DESIGN SPECIFICATIONS 
6.1 Gamification System 
6.1.1 Subfeatures to be Tested 
• 
Earn Points for Tagging (GAM.POINTS) 
• 
Unlock Badges (GAM.BADGES) 
• 
Display Leaderboard (GAM.LBD) 
6.1.2 Test Cases 
TC ID 
Requirement 
Priority 
Scenario 
Description 
GAM.POINTS.01 
Tag Counting 
High 
User tags 1 song, 
verify point 
increment 
GAM.BADGES.01 
Badge 
Unlocking 
Medium 
After tagging 10 
songs, badge 
appears on profile 
GAM.LBD.01 
Leaderboard 
Display 
Medium 
Leaderboard 
shows user’s rank 
after tagging 
 
6.2 Form Validation 
6.2.1 Subfeatures to be Tested 
• 
Registration Form (FORM.REG) 
• 
Login Form (FORM.LOGIN) 
• 
Empty and Invalid Fields (FORM.INVALID) 
 


5 
 
 
 
 
6.2.2 Test Cases 
TC ID 
Requirement 
Priority 
Scenario 
Description 
FORM.REG.01 
Required 
Fields 
High 
Submit 
registration form 
with empty 
fields, error 
messages appear 
FORM.REG.02 
Email Format 
Check 
Medium 
Enter invalid 
email, system 
rejects input 
FORM.LOGIN.01 
Wrong 
Credentials 
High 
Try to login with 
wrong password, 
system displays 
error 
FORM.INVALID.01 
Prevent 
Double 
Submit 
Medium 
Rapid double-
click on submit 
only sends one 
request 
 
6.3 Graphical User Interface (GUI) 
6.3.1 Subfeatures to be Tested 
• 
Start Tagging (GUI.STRT_BTN) 
• 
Submit Emotion (GUI.SUB_BTN) 
• 
View Profile (GUI.PROF_BTN) 
• 
Music Player Controls (GUI.MUSIC_BTN) 


6 
 
• 
Language Switch (GUI.LANG_BTN) 
• 
Navigation Bar (GUI.NAV) 
 
 
 
6.3.2 Test Cases 
TC ID 
Requirement 
Priority 
Scenario 
Description 
GUI.STRT_BTN.01 
Start Tagging 
Page 
High 
Open 
homepage, click 
"Start Tagging" 
button 
GUI.SUB_BTN.01 
Submit 
Emotion Tag 
High 
Select emotion 
and click submit 
while listening 
GUI.MUSIC_BTN.01 
Music 
Playback 
High 
Play, pause, 
skip, and return 
music controls 
GUI.LANG_BTN.01 
UI 
Localization 
Medium 
Switch between 
English and 
Turkish 
GUI.NAV.01 
Navigation 
Function 
High 
Click each nav 
bar item and 
verify 
redirection 
 
 
 
 


7 
 
6.4 Admin Panel 
6.4.1 Subfeatures to be Tested 
• 
User Management (ADM.USR) 
• 
Export Data (ADM.EXPORT) 
• 
View Statistics (ADM.STATS) 
• 
Review Tag Logs (ADM.REV_TAGS) 
 
 
 
6.4.2 Test Cases 
TC ID 
Requirement 
Priority 
Scenario 
Description 
ADM.USR.01 
Deactivate 
Account 
High 
Admin disables 
user and test 
login fails 
ADM.EXPORT.01 
Export CSV 
Data 
High 
Click export 
and verify 
downloaded file 
ADM.STATS.01 
View Tagging 
Stats 
High 
Access 
analytics and 
confirm data 
chart 
ADM.REV_TAGS.01 
Review Tag 
Logs 
Medium 
Admin filters 
and views 
historical tags 
 
 
 


8
