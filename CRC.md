# CRC Cards for Summit-climb!
https://docs.google.com/spreadsheets/d/1TlWUxr2fBvSS8JHyinzfO0rIm04t_aVtP9eRDK2bsw0/edit

# User
## User
| Responsibility | Collaborators |
| -------- | -------- |
| Knows its device-based user ID |  |
| Knows the user's name, email, and phone number |  |
| Knows the URL of the user's profile image |  |
| Knows whether the user has opted out of notifications |  |
| Knows its roles: entrant(default), campsite owner, admin |  |
| Validates that name is not empty and email/phone are well-formed |  |

## Campsite
| Responsibility | Collaborators |
| -------- | -------- |
| Knows its name, location, maximum occupancy, and average rating (summary info) |  |
| Knows its description, amenities, tags, price, promo image, rules, and cancellation policy |  |
| Knows its owner | User |
| Knows its map location | LocationService |
| Knows which dates are available and which are already booked | Reservation |
| Knows its currently active lottery, if any | Lottery |
| Checks whether it matches a filter of location, date range, and number of guests | LocationService |
| Recalculates its average rating when a rating is added or changed | Rating |

## WaitlistEntry
| Responsibility | Collaborators |
| -------- | -------- |
| Knows which entrant joined and which lottery it belongs to | User, Lottery |
| Knows when the entrant joined |  |
| Knows its result: WAITING, WON, LOST, DECLINED, or RESERVED |  |
| Allows itself to be removed only while the lottery registration is open | Lottery |
| Allows a WON entry to be declined or reserved only during the booking period | Lottery |

## Reservation
| Responsibility | Collaborators |
| -------- | -------- |
| Knows the entrant, the campsite, and the lottery it came from | User, Campsite, Lottery |
| Knows the reserved dates and number of guests |  |
| Knows its status: ACTIVE, CANCELLED, REJECTED, or COMPLETED |  |
| Records that the entrant accepted the campsite rules and policy | Campsite |
| Decides whether it is active or past based on today's date |  |
| Allows cancellation only while it is ACTIVE |  |

## Rating
| Responsibility | Collaborators |
| -------- | -------- |
| Knows the entrant, the campsite, and the star value | User, Campsite |
| Validates that the value is a whole number from 1 to 5 |  |
| Ensures one rating per entrant per campsite (a new rating replaces the old one) | CampsiteRepository |

## MainActivity
| Responsibility | Collaborators |
| -------- | -------- |
| On app launch, identifies the user by device and loads or creates their profile | ProfileController |
| Provides bottom navigation: Browse, My Lotteries, Reservations, Notifications, Profile | CampsiteListActivity, MyLotteriesActivity, MyReservationsActivity, NotificationsActivity, ProfileActivity |

## CampsiteListActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a search bar for campsite name or keywords | CampsiteSearchController |
| Displays filter options for location, date range, and number of guests | CampsiteSearchController |
| Displays the matching campsites as a scrollable list | CampsiteSearchController |
| Shows each campsite's name, location, maximum occupancy, and rating | Campsite |
| Opens the details screen when a campsite is tapped | CampsiteDetailsActivity |
| Opens the QR scanner when the scan button is tapped | QRScannerActivity |

## CampsiteDetailsActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays full campsite details: images, description, amenities, price, rules, policy | CampsiteSearchController, Campsite |
| Displays the campsite location on a map | LocationService |
| Shows the active lottery's dates, or 'No active lottery' | Lottery |
| Shows a Join/Leave Lottery button depending on the user's status | EntrantLotteryController |
| Lets the entrant give a 1–5 star rating | CampsiteSearchController |

## QRScannerActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Opens the camera and scans a promotional QR code | QRCodeService |
| Opens the details screen for the campsite in the code | CampsiteDetailsActivity |
| Shows an error if the code is invalid or the campsite no longer exists | CampsiteSearchController |

## MyLotteriesActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the lotteries the entrant has joined, with status: pending, won, or lost | EntrantLotteryController |
| For a won lottery, shows Reserve and Decline buttons | ReservationActivity, EntrantLotteryController |
| Asks for confirmation before declining | EntrantLotteryController |

## ReservationActivity
| Responsibility | Collaborators |
| -------- | -------- |
| If the lottery has several campsites, lets the entrant choose one | ReservationController |
| Displays a calendar of the dates still available and lets the entrant pick dates | ReservationController |
| Displays the campsite rules and policy with a required 'I have read' checkbox | Campsite |
| Confirms the reservation and shows success, or 'dates no longer available' | ReservationController |

## MyReservationsActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the entrant's reservations in Active and Past tabs | ReservationController |
| Shows each reservation's status, including ones rejected by the owner | Reservation |
| Lets the entrant cancel an active reservation after a confirmation dialog | ReservationController |

## NotificationsActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the entrant's notifications, newest first (won, lost, reserved, cancelled, owner messages) | NotificationController |
| Opens the related lottery or reservation when a notification is tapped | MyLotteriesActivity, MyReservationsActivity |

## ProfileActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the user's name, email, phone, and profile image | ProfileController |
| Lets the user edit name, email, and phone, and shows validation errors | ProfileController |
| Lets the user upload or replace their profile image | ProfileController |
| Displays a switch to turn notifications on or off | |
| Displays the app policy and guidelines | ProfileController |
| Lets the user delete their profile after a confirmation dialog | |


## EntrantLotteryController
| Responsibility | Collaborators |
| -------- | -------- |
| Adds the current user to an active lottery's waitlist | Lottery, WaitlistEntry, LotteryRepository |
| Rejects the join if the lottery is closed, full, or already joined, and explains why | Lottery |
| Removes the current user from a waitlist while registration is open | Lottery, LotteryRepository |
| Provides the list of lotteries the user joined and each result | WaitlistEntry, LotteryRepository |
| Provides the won lotteries that are still in their booking period | Lottery, WaitlistEntry |
| Declines a won lottery for the user | Lottery, WaitlistEntry, LotteryRepository |

## ReservationController
| Responsibility | Collaborators |
| -------- | -------- |
| Provides the campsites in a won lottery and each one's available dates | Lottery, Campsite, ReservationRepository |
| Refuses to reserve until the entrant accepts the rules and policy | Reservation, Campsite |
| Creates the reservation first-come first-served, failing if the dates were just taken | Reservation, ReservationRepository |
| Marks the user's waitlist entry as RESERVED | WaitlistEntry, LotteryRepository |
| Sends a reservation confirmation notification | Notification, NotificationRepository |
| Provides the user's active and past reservations | ReservationRepository |
| Cancels an active reservation and frees its dates | Reservation, ReservationRepository |
| Sends a cancellation confirmation notification | Notification, NotificationRepository |

## NotificationController
| Responsibility | Collaborators |
| -------- | -------- |
| Provides the current user's notifications, newest first | NotificationRepository |
| Listens for new notifications in real time and updates the screen | NotificationRepository |
| Marks a notification as read | Notification, NotificationRepository |

## ImageService
| Responsibility | Collaborators |
| -------- | -------- |
| Uploads a profile image to Firebase Storage and returns its URL | User, UserRepository |
| Deletes a user's profile image when the image is replaced or the profile is deleted | UserRepository |
| Loads an image from its URL for display |  |
| Gets all uploaded images (campsite and profile) with who each belongs to | User, Campsite, AdminController |
| Deletes any image and clears the link to it on its campsite or profile | User, Campsite, AdminController |

## UserRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'users' collection in Firestore |  |
| Gets the user for this device, or creates a new one on first launch | User |
| Saves profile changes and the notification opt-out setting | User |
| Deletes the user along with their waitlist entries and profile image | LotteryRepository, ImageService |
| Gets all users | User, AdminController | 
| Deletes any user | User, AdminController |

## CampsiteRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'campsites' collection in Firestore |  |
| Gets one campsite by its ID | Campsite |
| Queries campsites by keyword, location, date, and number of guests | Campsite |
| Saves a rating and updates the campsite's average rating in one transaction | Rating, Campsite |
| Gets all campsites | Campsite, AdminController |
| Deletes a campsite | Campsite, AdminController |

## LotteryRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'lotteries' collection and its 'entries' subcollection in Firestore |  |
| Gets a lottery and the campsites it includes | Lottery, Campsite |
| Adds a waitlist entry in a transaction so the waitlist cap is never exceeded | WaitlistEntry |
| Removes a waitlist entry | WaitlistEntry |
| Gets all waitlist entries for a user | WaitlistEntry |
| Updates an entry's result (WON, LOST, DECLINED, RESERVED) | WaitlistEntry |
| Gets and removes all lotteries and waitlist entries for a campsite | Lottery, WaitlistEntry, AdminController |

## ReservationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'reservations' collection in Firestore |  |
| Saves a reservation in a transaction, only if every chosen date is still free | Reservation, Campsite |
| Gets a user's reservations, split into active and past | Reservation |
| Sets a reservation to CANCELLED and frees its dates | Reservation, Campsite |
| Gets and removes all reservations for a campsite | Reservation, Campsite, AdminController |

## NotificationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'notifications' collection in Firestore |  |
| Saves a notification for a recipient | Notification |
| Gets a user's notifications newest first, and listens for new ones | Notification |
| Marks a notification as read | Notification |
| Gets all notifications, optionally filtered by type | Notification, AdminController |

# Admin
## AdminController
| Responsibility | Collaborators |
| -------- | -------- |
| Checks that the current user has the admin role | User |
| Provides all campsites, profiles, and uploaded images for browsing | CampsiteRepository, UserRepository, ImageService |
| Removes a campsite and cleans up its lotteries, waitlist entries, reservations, and images | CampsiteRepository, LotteryRepository, ReservationRepository, ImageService |
| Removes a profile along with its waitlist entries and profile image | UserRepository, ImageService |
| Removes a campsite owner, along with their campsites | UserRepository, CampsiteRepository |
| Removes an image and clears the link to it on its campsite or profile | ImageService, Campsite, User |
| Notifies the entrants whose reservation or lottery was removed | Notification, NotificationRepository |
| Provides all notifications, and only owner-to-entrant messages when filtered | Notification, NotificationRepository |
| Lets an admin use the app as an owner or entrant | User |

## AdminDashboardActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Shows the admin home screen with links to browse campsites, profiles, images, and logs | AdminController |
| Only opens if the current user is an admin | AdminController |
| Lets the admin switch to acting as an entrant or campsite owner with the same profile | MainActivity, AdminController |

## AdminCampsitesActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays all campsites as a scrollable list | AdminController |
| Opens a campsite’s details when tapped | CampsiteDetailsActivity |
| Lets the admin remove a campsite after a confirmation dialog | AdminController |
| Shows success or an error after removing | AdminController |

## AdminProfilesActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays all profiles as a scrollable list, showing each user’s role | AdminController |
| Lets the admin remove a profile after a confirmation dialog | AdminController |
| Lets the admin remove a campsite owner who breaks the app policy, after a confirmation dialog | AdminController |

## AdminImagesActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays all uploaded images (campsite or profile) and who each belongs to | AdminController, ImageService |
| Lets the admin remove an image after a confirmation dialog | AdminController |

## AdminLogsActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the log of all notifications, newest first | AdminController |
| Lets the admin filter the log to only messages from owners to entrants who reserved | AdminController |

# Notification
| Responsibility | Collaborators |
| -------- | -------- |
| Knows who sent it, who receives it, what it says, and when it was sent | User |
| Knows its kind (whether it’s a lottery result, reservation update, owner message), so it can be filtered | |
| Knows whether it has been read | |
| Is created when something changes (lottery win or loss, reservation being confirmed, etc.) | Lottery, Reservation |
| Is not delivered if the recipient has turned off notifications | User |
| Can be saved as a CSV file for confirmations | CsvExporter |
| Can be listed in full, or only owner-to-entrant messages, for admin review | NotificationRepository |

# Lottery 
| Responsibility | Collaborators |
| -------- | -------- |
| Keep the lottery details: which campsite(s), signup period, booking period, number of winners | Campsite |
| Let the owner change the lottery details | LotteryRepository |
| Keep track of what stage the lottery is in | LotteryRepository |
| Let an entrant join the waitlist, if the lottery is open and not full | WaitlistEntry, User |
| Let an entrant leave the waitlist | WaitlistEntry |
| Pick the winners at random when signup ends | WaitlistEntry|
| Record who won and who lost, and tell them | WaitlistEntry, Notification |
| Show winners the dates they can book, and the campsite choices if there are several | Campsite, Reservation |
| Let a winner decline, and end the lottery when the booking period is over | Reservation, WaitlistEntry |
| Give the owner the list of people on the waitlist | WaitlistEntry, User |
| Be closed or removed when its campsite or owner is removed | AdminController, CampsiteRepository |

# LocationService
| Responsibility | Collaborators |
| -------- | -------- |
| Attach a map location to a campsite | Campsite |
| Show a campsite’s location on a map | Campsite |
| Check whether a campsite is within a search area or radius | CampsiteSearchController |
| Calculate distance between two points | Campsite |

# CampsiteSearchController
| Responsibility | Collaborators |
| -------- | -------- |
| Search campsites | CampsiteRepository|
| Filter by location, date, and number of guests | CampsiteRepository, LocationService |
| Provide the filtered list with summary info including name, location, maximum occupancy, and rating | Campsite |
| Provide campsite details, including from a scanned QR code | Campsite, QRCodeService |
| Join an active lottery from the details screen | Lottery |
| Save a rating for a campsite | Campsite, CampsiteRepository |

# ProfileController
| Responsibility | Collaborators |
| -------- | -------- |
| Update name, email, and phone | User, UserRepository |
| Identify the user by device, with no username or password | User, UserRepository |
| Upload or replace the profile image | ImageService |
| Delete the profile | UserRepository, ImageService |
| Save the notification opt-out setting | User|
| Show the app policy and guidelines | |

