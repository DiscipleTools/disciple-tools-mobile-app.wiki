### CONTACT/GROUP LIST

| ONLINE | OFFLINE |
| ------ | ------- |
| 1. Auto [RefreshControl](https://facebook.github.io/react-native/docs/refreshcontrol.html) | 1. Auto RefreshControl |
| 2. API Request (GET): Get List | 2. API Request (GET): Get List (Queued for later) |
| 3. API Response: Update State | 3. Render List from State |
| 4. Render List from State | |

*We are assuming that the API Request/Response and State Update takes place before RefreshControl animation is completed*

### CREATE CONTACT/GROUP (same behavior)

| ONLINE | OFFLINE |
| ------ | ------- |
| 1. Update State w/ Contact/Group data AND Temporary ID | 1. Update State w/ Contact/Group data AND Temporary ID |
| 2. API Request (POST): Create Contact/Group | 2. API Request (POST): Create Contact/Group (Queued for later) |
| 3. Display Toast to User | 3. Display Toast to User |
| 4. (Future) API Response: Update State (replace Temp. ID) | 4. (Online AND Future) API Response: Update State (replace Temp. ID) |

### EDIT CONTACT/GROUP

| ONLINE | OFFLINE (exists only locally) | OFFLINE (exists in remote D.T API)
| ------ | ------- | ------- |
| 1. Update State w/ Contact/Group data | 1. Update State w/ Contact/Group data AND retain Temporary ID | 1. Update State w/ Contact/Group data AND Temporary ID |
| 2. API Request (POST): Update Contact/Group | 2. API Request (POST): Update Contact/Group (Queued for later) *Remove any existing POST Request w/ same Temp. ID in `Request Queue` __UNLESS__ it is the CREATE Request* | 2. API Request (POST): Update Contact/Group (Queued for later) *Remove any existing POST Request w/ same ID in `Request Queue`* |
| 3. Display Toast to User | 3. Display Toast to User | 3. Display Toast to User |
| *Not necessary to handle API Response bc we're pushing latest State, but we could for consistency sake* | (Online AND Future) API Response: (Create AND Edit) Update State (replace Temp. ID) | 4. (Online AND Future) API Response: Update State |

### AUTHENTICATION

| ONLINE | OFFLINE | OFFLINE (never before online) |
| ------ | ------- | ------- |
| 1. Check whether local cache contains *active* JWT Token | 1. Check whether local cache contains *active* JWT Token | 1. Check whether local cache contains *active* JWT Token |
| 2a. If `YES`, then Navigate to `HOME` Screen | 2a. If `YES`, then Navigate to `HOME` Screen | 2. Enter PIN #, then Navigate to `HOME` Screen |
| 2b. If `NO`, then Navigate to `LOGIN` Screen | 2b. If `NO`, Enter PIN #, then Navigate to `HOME` Screen | |
| 3. API Request (POST): JWT-Auth | | |
| 4. API Response: Update local JWT cache | | |

### Open Questions

1. **How to best handle option values (i.e., Source, Location) in OFFLINE Mode?**
1. How to handle any sort of whitelabeling (i.e., organizational-specific icons/theme, language-specific icons) in OFFLINE Mode?
1. Placeholders for OFFLINE Mode in places where there is not yet any data
