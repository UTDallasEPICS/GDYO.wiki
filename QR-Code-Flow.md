# Instructor-center Flow

1. The instructor actively scans each student's QR code
2. After scanning, the instructor's GDYO app will check the student with the system
3. Student's attendance screen will be updated accordingly

Pros:
- Convert from paperwork to virtual tools

Cons:
- Instructor/Volunteer needs to actively take attendance for hundreds of students

# Central Regenerated QR Code Flow

1. The instructor's device or a provided device (iPhone, iPad, ...) that can access the GDYO app as admins will be "Central Stations"
2. These "Central Stations" will provide unique attendance QR codes
3. Students come by these stations to scan the QR code and check-in
4. After a student scans, the QR code on that "Central Station" will be regenerated into a new one
5. After a student scans, his/her screen will be updated together with the information in the system

Pros:
- Less effort for instructors + volunteers
- Regenerated QR codes prevent students from taking pictures of QR codes and sending them to their friends

Cons:
- Might need to invest in iPhones/iPads dedicated to being "Central Stations"
- "Central Stations" need to be kept open and charged all the time during attendance

# More Resources

- https://www.reddit.com/r/reactnative/comments/py5cfp/qr_code_opening_app_to_specific_screen_in_react/
- https://reactnavigation.org/docs/deep-linking/
- https://reactnative.dev/docs/linking#enabling-deep-links
- https://docs.expo.dev/guides/linking/#testing-urls
