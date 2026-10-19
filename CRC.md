# CRC Cards for Summit-climb!
https://docs.google.com/spreadsheets/d/1TlWUxr2fBvSS8JHyinzfO0rIm04t_aVtP9eRDK2bsw0/edit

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
| Shows a Join Waitlist or Leave Waitlist button depending on the user's status | EntrantLotteryController |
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
| Opens the settings screen | SettingsActivity |

## SettingsActivity
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a switch to turn notifications on or off | ProfileController |
| Displays the app policy and guidelines | ProfileController |
| Lets the user delete their profile after a confirmation dialog | ProfileController |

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
| Exports a reservation or cancellation confirmation as CSV | CsvExporter |

## NotificationController
| Responsibility | Collaborators |
| -------- | -------- |
| Provides the current user's notifications, newest first | NotificationRepository |
| Listens for new notifications in real time and updates the screen | NotificationRepository |
| Marks a notification as read | Notification, NotificationRepository |

## CsvExporter
| Responsibility | Collaborators |
| -------- | -------- |
| Converts a reservation into CSV: campsite, dates, guests, price, and status | Reservation, Campsite |
| Saves the CSV file to the device so the entrant can open or share it |  |

## ImageService
| Responsibility | Collaborators |
| -------- | -------- |
| Uploads a profile image to Firebase Storage and returns its URL | User, UserRepository |
| Deletes a user's profile image when the image is replaced or the profile is deleted | UserRepository |
| Loads an image from its URL for display |  |

## UserRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'users' collection in Firestore |  |
| Gets the user for this device, or creates a new one on first launch | User |
| Saves profile changes and the notification opt-out setting | User |
| Deletes the user along with their waitlist entries and profile image | LotteryRepository, ImageService |

## CampsiteRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'campsites' collection in Firestore |  |
| Gets one campsite by its ID | Campsite |
| Queries campsites by keyword, location, date, and number of guests | Campsite |
| Saves a rating and updates the campsite's average rating in one transaction | Rating, Campsite |

## LotteryRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'lotteries' collection and its 'entries' subcollection in Firestore |  |
| Gets a lottery and the campsites it includes | Lottery, Campsite |
| Adds a waitlist entry in a transaction so the waitlist cap is never exceeded | WaitlistEntry |
| Removes a waitlist entry | WaitlistEntry |
| Gets all waitlist entries for a user | WaitlistEntry |
| Updates an entry's result (WON, LOST, DECLINED, RESERVED) | WaitlistEntry |

## ReservationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'reservations' collection in Firestore |  |
| Saves a reservation in a transaction, only if every chosen date is still free | Reservation, Campsite |
| Gets a user's reservations, split into active and past | Reservation |
| Sets a reservation to CANCELLED and frees its dates | Reservation, Campsite |

## NotificationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'notifications' collection in Firestore |  |
| Saves a notification for a recipient | Notification |
| Gets a user's notifications newest first, and listens for new ones | Notification |
| Marks a notification as read | Notification |