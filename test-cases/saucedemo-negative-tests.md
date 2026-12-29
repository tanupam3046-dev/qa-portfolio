# Negative Test Cases — SauceDemo (Swag Labs)

**URL:** https://www.saucedemo.com/  
**Tester:** Anupam Tripathi  
**Date:** 2026-12-29  
**Environment:** Linux Mint, Google Chrome  

| TC ID | Scenario | Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-005 | Login with locked-out user | 1. Enter `locked_out_user`<br>2. Enter `secret_sauce`<br>3. Click `Login` | Error banner: `Epic sadface: Sorry, this user has been locked out.` | Same error banner displayed | Pass |
| TC-006 | Login with invalid password | 1. Enter `standard_user`<br>2. Enter `wrong_password`<br>3. Click `Login` | Error banner: `Epic sadface: Username and password do not match any user in this service` | Same error banner displayed | Pass |
| TC-007 | Login with invalid username | 1. Enter `unknown_user`<br>2. Enter `secret_sauce`<br>3. Click `Login` | Error banner: `Epic sadface: Username and password do not match any user in this service` | Same error banner displayed | Pass |
| TC-008 | Login with both fields empty | 1. Leave Username & Password blank<br>2. Click `Login` | Error banner: `Epic sadface: Username is required` | Same error banner displayed | Pass |
| TC-009 | Login with empty password | 1. Enter `standard_user`<br>2. Leave Password blank<br>3. Click `Login` | Error banner: `Epic sadface: Password is required` | Same error banner displayed | Pass |
| TC-010 | Checkout with empty First Name | 1. Log in as `standard_user`, add 1 item, go to Cart → `Checkout`<br>2. Leave First Name blank, enter Last Name & Zip<br>3. Click `Continue` | Error banner: `Error: First Name is required` | Same error banner displayed | Pass |
| TC-011 | Checkout with empty Last Name | 1. At Checkout, enter First Name & Zip, leave Last Name blank<br>2. Click `Continue` | Error banner: `Error: Last Name is required` | Same error banner displayed | Pass |
| TC-012 | Checkout with empty Postal Code | 1. At Checkout, enter First Name & Last Name, leave Zip/Postal Code blank<br>2. Click `Continue` | Error banner: `Error: Postal Code is required` | Same error banner displayed | Pass |
