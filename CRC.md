# CRC Cards for Summit-climb!

You can find our google spreadsheet version here: [Click Here!](https://docs.google.com/spreadsheets/d/1TlWUxr2fBvSS8JHyinzfO0rIm04t_aVtP9eRDK2bsw0/edit)

# User

## CampsiteListScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a search bar for campsite name or keywords | CampsiteSearchController |
| Displays filter options for location, date range, number of guests, and tagging | CampsiteSearchController |
| Displays the matching campsites as a scrollable list | CampsiteSearchController |
| Shows each campsite's name, location, maximum occupancy, and rating | Campsite |
| Opens the details screen when a campsite is tapped | CampsiteDetailssScreen|
| Opens the QR scanner when the scan button is tapped | CampsiteListScreen |

## CampsiteDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays full campsite details: images, description, location, amenities, price, rules, policy | CampsiteSearchController, Campsite |
| Shows the active lottery's dates, or 'No active lottery' | Lottery |
| Shows a Join/Leave Lottery button depending on the user's status | EntrantLotteryController |

## CampsiteForm
| Responsibility | Collaborators |
| -------- | -------- |
| Displays reusable campsite information fields | Campsite, OwnerCampsiteController |
| Provides entered campsite details to the calling screen | OwnerRegisterCampsite, OwnerEditCampsite |

## CampsiteDialogs
| Responsibility | Collaborators |
| -------- | -------- |
| Lets a user choose to open the details screen for the campsite in the code | CampsiteDetailsScreen |
| Shows an error if the code is invalid or the campsite no longer exists | CampsiteSearchController |
| Lets a user choose to save the QR code in their gallery | ImageService |

## MyLotteriesScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the lotteries the entrant has joined, with status: waiting, won, or lost | EntrantLotteryController |
| For a won lottery, shows Reserve and Decline buttons | ReservationsScreen, EntrantLotteryController |
| Asks for confirmation before declining | EntrantLotteryController |

## ReservationScreen
| Responsibility | Collaborators |
| -------- | -------- |
| If the lottery has several campsites, lets the entrant choose one | ReservationController |
| Displays a calendar of the dates still available and lets the entrant pick dates | ReservationController |
| Displays the campsite rules and policy with a required 'I have read' checkbox | Campsite |
| Confirms the reservation and shows success, or 'dates no longer available' | ReservationController |

## MyReservationsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the entrant's reservations in Active and Past tabs | ReservationController |
| Shows each reservation's status, including ones rejected by the owner | Reservation |
| Lets the entrant cancel an active reservation after a confirmation dialog | ReservationController |

## NotificationsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the entrant's notifications, newest first (won, lost, reserved, cancelled, owner messages) | NotificationController |
| Opens the related lottery or reservation when a notification is tapped | MyLotteriesScreen, MyReservationsScreen |
| Lets the entrant submit a rating and review | CampsiteSearchController, Rating |

## ProfileScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the user's name, email, phone, and profile image | ProfileController |
| Lets the user edit name, email, and phone, and shows validation errors | ProfileController |
| Lets the user upload or replace their profile image | ProfileController |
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

## NotificationController
| Responsibility | Collaborators |
| -------- | -------- |
| Retrieves the current user's notifications, newest first | NotificationRepository |
| Observes notification updates and makes them available to the screen | NotificationRepository |
| Marks a notification as read | Notification, NotificationRepository |

## MessagesScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the user's conversations or messages | ConversationController, MessageRepository |
| Opens a selected conversation | ConversationScreen |

## ConversationController
| Responsibility | Collaborators |
| -------- | -------- |
| Loads the message for a conversation | Notification, AdminController|
| Sends a message and updates the conversation | AdminController |
| Observes conversation changes and read status | AdminController |

# Campsite Owners

## OwnerCampsites
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the owner's campsites as a scrollable list | OwnerCampsiteController |
| Displays each campsite's name, location, rating, capacity, cost | Campsite, OwnerCampsiteController |
| Shows a lottery status badge to reflect lottery's state | Campsite, Lottery, OwnerCampsiteController |
| Opens the campsite registration screen when add button is pressed | OwnerRegisterCampsite |
| Opens the campsite's details when a campsite is tapped | OwnerCampsiteDetails |

## OwnerCampsiteDetails
| Responsibility | Collaborators |
| -------- | -------- |
| Shows campsite details: description, location, amenities, price, rating and availability | OwnerCampsiteController, Campsite |
| Displays the promotional image for the campsite | OwnerCampsiteController, Campsite |
| Shows a lottery status badge to reflect the state of the campsite's lottery | OwnerLotteryController, Lottery |
| Displays the active lottery's dates and waitlist size | OwnerLotteryController, Lottery |
| Displays an availability calendar with booked dates highlighted | OwnerReservationController |
| Opens the campsite editing screen when edit button is pressed | OwnerEditCampsite |
| Opens the lottery setup screen when lottery button is pressed | CreateLotteryScreen |
| Opens the management options screen when manage button is pressed | ManageCampsiteScreen|

## OwnerRegisterCampsite
| Responsibility | Collaborators |
| -------- | -------- |
| Allows the owner to add an optional promotional photo of the campsite | OwnerCampsiteController |
| Allows the owner to enter the campsite name, town and province, and description | OwnerCampsiteController |
| Allows the owner to set the price per night | OwnerCampsiteController |
| Allows the owner to set the maximum occupancy | OwnerCampsiteController |
| Allows the owner to select the available amenities | OwnerCampsiteController |
| Lets the owner add tags | OwnerCampsiteController |
| Lets the owner enter the rules and policies | OwnerCampsiteController |
| Registers the campsite when the register button is pressed | OwnerCampsiteController |

## OwnerEditCampsite
| Responsibility | Collaborators |
| -------- | -------- |
| Allows the owner to edit campsite details including name, location, price per night, max occupancy, description, location, amenities, tags, and rules and policies | OwnerCampsiteController, Campsite |
| Saves the changes when the save button is pressed | OwnerCampsiteController |
| Returns to campsite details after changes are saved | OwnerCampsiteDetails |

## ManageCampsiteScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the selected campsite's name, city, and province | OwnerCampsiteController, Campsite |
| Displays the campsite's lottery status using a reusable badge | StatusBadge, Lottery |
| Displays the number of active reservations  | OwnerReservationController|
| Displays the number of entrants in the lottery | OwnerLotteryController|
| Opens the reservations when reservations is tapped | OwnerReservationController
| Opens the lottery’s waitlist when waitlist is tapped | WaitlistScreen |
| Opens the  sent notifications screen when Sent Notifications is tapped | SentNotificationsScreen |
| Opens the campsite’s QR code when QR Code is tapped | ManageQRCodeScreen|

## ManageQRCodeScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite’s QR code | OwnerCampsiteController, QRCodeService |
| Displays the campsite's name and ID  | OwnerCampsiteController, Campsite |
| Lets the owner save the QR code to their gallery | QRCodeService |
| Lets the owner share the QR code through the device's share options | QRCodeService |

## CreateLotteryScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a scrollable list of lottery information | OwnerLotteryController, Campsite, Lottery |
| Allows a campsite owner to select one or more of their campsites  | OwnerLotteryController|
| Allows a campsite owner to choose registration period dates | OwnerLotteryController|
| Allows a campsite owner to choose registration booking period | OwnerLotteryController|
| Allows a campsite owner to set the max number of winners per campsite | OwnerLotteryController|
| Allows campsite owners to limit waitlist and set max entrants | OwnerLotteryController|
| Displays a message that winners are drawn automatically and waitlist entrants are notified | OwnerLotteryController, Lottery |
| Returns to campsite details after list lottery button is pressed | OwnerLotteryController, OwnerCampsiteDetails|
| Opens in edit mode for an existing lottery until registration closes|  |

## WaitlistScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite's name | Campsite |
| Displays the lottery status using a reusable badge | StatusBadge, OwnerLotteryController, Lottery |
| Displays the number of entrants and waitlist capacity | OwnerLotteryController, Lottery |
| Displays the date the winners are drawn | OwnerLotteryController, Lottery |
| Displays the entrants as a scrollable list | OwnerLotteryController |
| Shows each entrant's initials, name, and waitlist join date | WaitlistEntry, User, OwnerLotteryController |
| Provides the owner with a notify entrants button for the waitlist | OwnerNotificationController |
| Lets the owner enter a notification title and message | OwnerNotificationController |
| Returns to the waitlist when notification is sent or is dismissed | WaitlistScreen |
| Displays the number of notification recipients | OwnerLotteryController |

## SentNotificationsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite's name | OwnerCampsiteController, Campsite |
| Displays the notifications the owner sent for this campsite as a scrollable list where newest messages are first | OwnerNotificationController |
| Displays each notification’s title, a preview of its message, and the date it was sent | OwnerNotificationController, Notification |
| Displays the number of entrants that each notification was sent to | OwnerNotificationController |

## OwnerReservationsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite's name and the number of active reservations | OwnerReservationController, Campsite |
| Displays active, past, and cancelled reservations in separate tabs | OwnerReservationController |
| Shows the reservations as a scrollable list | OwnerReservationController |
| Shows each entrant's initials, name, dates, length of stay, and number of guests | Reservation, User, OwnerReservationController |
| Displays a badge for cancelled reservations: "Rejected by you" or "Cancelled by guest" | OwnerReservationController, Reservation  |
| Opens a reservation's details when it is tapped | OwnerReservationDetailsScreen |
| Allows campsite owner to reject an active reservation with the reject button | ConfirmDialog |
| Displays a confirmation after a rejection and moves reservation to cancelled tab | OwnerReservationController |

## OwnerReservationDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite's name | OwnerReservationController, Campsite |
| Displays the entrant's initials, name, and reservation status badge | OwnerReservationController, Reservation, User |
| Displays reservation information: dates, length of stay, number of guests, total price | OwnerReservationController, Reservation, Campsite |
| Shows whether the entrant accepted the campsite rules | OwnerReservationController, Reservation |
| Opens conversation with entrant when message button is pressed | ConversationScreen |
| Lets the owner reject the reservation with the reject button | OwnerReservationController, |

## ConversationScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays entrant's name | OwnerNotificationController, User |
| Displays the campsite's name | OwnerNotificationController, Campsite |
| Displays the conversation as a scrollable list with oldest messages first | OwnerNotificationController, Notification |
| Shows each message's timestamp | OwnerNotificationController, Notification |
| Shows whether a message was read | OwnerNotificationController, Notification |
| Allows the owner to type and send messages | OwnerNotificationController |
| Updates conversation when new messages arrive | OwnerNotificationController |

## OwnerNotificationController
| Responsibility | Collaborators |
| -------- | -------- |
| Provides all notifications that an owner sent for a campsite including details: title, message, date | Notification, NotificationRepository |
| Provides the conversation messages between an entrant and owner with timestamps and read status | Notification, NotificationRepository |
| Provides the entrant's name, campsite's name, and reservation dates | User, Campsite, Reservation |
| Sends a message from owner to entrant who has a reservation at the campsite  | Notification, NotificationRepository |
| Marks entrant’s messages as read when the owner opens the conversation | Notification, NotificationRepository |
| Sends a rejection notification to the entrant after a reservation is rejected | Notification, NotificationRepository |
| Listens for new messages | NotificationRepository |
| Sends a notification to each waitlist entrant that can receive notifications | OwnerLotteryController, Notification, NotificationRepository  |

## OwnerReservationController
| Responsibility | Collaborators |
| -------- | -------- |
| Rejects an active reservation by setting status to REJECTED | Reservation, ReservationRepository |
| Updates booked dates if reservation is rejected | Reservation, ReservationRepository |
| Provides a campsite’s booked dates for the calendar  | Campsite, Reservation, ReservationRepository |
| Provides the status of each campsite reservation: Active, Past, and Cancelled | Reservation, ReservationRepository |
| Provides the number of active reservations | ReservationRepository |
| Provides reservation information including entrant initials and names, dates, length of stay, and number of guests | Reservation, User |
| Provides information on whether a cancelled reservation was rejected by the owner or cancelled by the guest | Reservation |
| Provides a reservation’s status, total price, and whether the entrant accepted the rules | Reservation, Campsite |

## OwnerLotteryController
| Responsibility | Collaborators |
| -------- | -------- |
| Checks that the current user owns the campsites in a lottery | Lottery, Campsite, User |
| Validates the lottery details to ensure that all fields are completed and follow content requirements | Lottery |
| Creates a lottery and links it to the campsites selected by the owner | Lottery, Campsite, LotteryRepository |
| Saves changes to a lottery’s details unless registration has closed | Lottery, LotteryRepository |
| Provides the owner’s approved campsites that can be used in a new lottery | Campsite, CampsiteRepository |
| Provides the waitlist of the campsite’s lottery with each entrant’s initials, name, and waitlist join date | Lottery, WaitlistEntry, User, LotteryRepository |
| Provides the lottery status, draw date, number of entrants, and waitlist capacity | Lottery, WaitlistEntry, LotteryRepository |

## OwnerCampsiteController
| Responsibility | Collaborators |
| -------- | -------- |
| Checks that the current user owns a campsite before accessing campsite information| Campsite, User |
| Validates that campsite information is filled in and follows the correct format | Campsite |
| Saves edits to an owner's campsite | Campsite, CampsiteRepository |
| Replaces campsite's promotional image | ImageService, Campsite |
| Registers a new campsite | Campsite, CampsiteRepository |
| Provides the owner’s campsites as a list with name, location, rating, capacity, cost, and lottery status | Campsite, CampsiteRepository, Lottery, LotteryRepository |
| Provides the campsite’s QR code image, name, and ID | Campsite, QRCodeService |
| Provides details of each campsite including description, location, amenities, price, rating, and promotional image | Campsite, CampsiteRepository |

# Admin

## Admin
| Responsibility | Collaborators |
| -------- | -------- |
| Stores user information needed for the admin to review profiles | User |
| Stores the user's account status (active or deactivated) | User |
| Stores the number of reservations and campsite listings belonging to the user | Reservation, Campsite |
| Stores whether the profile has been flagged and the reasons why | AdminFlagging |
| Provides profile information for display in the admin profile list | AdminManageProfiles, AdminProfileDetailsScreen |

## AdminProfilesRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Loads and monitors all user profiles | FirebaseFirestore |
| Loads users for admin flagging | User, AdminFlagging |
| Counts each user's reservations and campsite listings | |
| Activates, deactivates, and flags user accounts | FirebaseFirestore, User |
| Loads a user's reservations and campsite listings | FirebaseFirestore, AdminManageProfiles, AdminCampsitesScreen |
| Converts Firestore documents into admin views | AdminManageProfiles, AdminCampsiteScreen, AdminLogsScreen |
| Stops live updates and handles Firestore errors | FirebaseFirestore |


## AdminFlagging
| Responsibility | Collaborators |
| -------- | -------- |
| Checks all user profiles for missing name, email, or phone number | AdminProfilesRepository, User |
| Checks all campsite listings for missing images, location, price, or available dates | CampsiteRepository, Campsite |
| Identifies users and campsites that should be flagged, skipping those already flagged | User, Campsite |
| Saves the flagged status of users and campsites | AdminProfilesRepository, CampsiteRepository |
| Provides reasons explaining why a user or campsite was flagged | User, Campsite |
| Reports the number of newly flagged users and campsites after each check | |
| Handles errors when loading users or campsites or saving flags | AdminProfilesRepository, CampsiteRepository |

## AdminDashboardScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Shows the admin home screen with links to browse campsites, profiles, images, notifications, messages and reviews | AdminCampsitesScreen, AdminProfilesScreen, AdminLogsScreen |
| Only opens if the current user is an admin | AdminController |
| Lets the admin switch to acting as an entrant or campsite owner with the same profile | MainActivity, AdminController |

## AdminCampsitesScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays all campsites as a scrollable list | AdminController |
| Opens a campsite’s admin details when tapped | AdminCampsitesScreen |
| Lets the admin view, approve, or reject a listing | AdminController |
| Has a search bar for listing names or keywords | AdminController |
| Has buttons to show pending, approved, hidden, or rejected listings | AdminController |

## AdminCampsiteDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the campsite's admin notes and upcoming bookings | AdminController |
| Lets the admin edit or remove the campsite's images | AdminController, ImageService |
| Has a campsite actions dropdown: lottery status, remove campsite, and owner profile details | AdminController |
| Shows the lottery status and lets the admin change it (open, upcoming, closed) | AdminController |
| Asks for confirmation in a popup before removing the campsite | AdminController |
| Opens the owner's profile when profile details is chosen | AdminProfileDetailsScreen |

## AdminProfileDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays personal info, member status, and whether the profile is flagged | AdminController |
| Has an account status dropdown: deactivate the profile, reactivate it, or remove a campsite owner profile | AdminController |
| Asks for confirmation in a popup before deactivating an account indefinitely | AdminController |
| Has a bookings dropdown that shows the user's bookings and lets the admin activate or deactivate one | AdminController |
| Has a listings button that shows the owner's campsites | AdminCampsitesScreen |
| Provides admin actions for managing the profile | AdminController |

## AdminLogsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays all uploaded images (campsite or profile) and who each belongs to | AdminController, ImageService |
| Lets the admin remove an image with the bin button after a confirmation popup | AdminController |
| Has filters for campsite images, profile images, or all | AdminController |
| Displays owner-to-entrant messages as a list | AdminController |
| Has a search bar for users or campsites, and a filter for date and campsite | AdminController |
| Opens one conversation | AdminController |
| Opens the owner's or entrant's profile from a message | AdminProfileDetailsScreen |
| Displays the log of all notifications as a list | AdminController |
| Has a filter for users or campsites | AdminController |
| Opens one notification to show the notification sent, the user, and the campsite they won | AdminController |

## AdminNotificationDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays the details of a selected notification | AdminController, Notification |
| Shows the notification's recipient and related campsite information | Notification, Campsite |

## AdminController
| Responsibility | Collaborators |
| -------- | -------- |
| Checks that the current user is an admin and that the admin key is correct | User |
| Provides campsite listings, searched by keyword, and filtered by status (pending, approved, hidden, rejected) | CampsiteRepository |
| Approves, rejects, or hides a listing | Campsite, CampsiteRepository |
| Provides all profiles, searched by name or email and filtered by status (active, deactivated) | UserRepository |
| Deactivates or reactivates an account indefinitely | User, UserRepository|
| Marks a profile as flagged | User, UserRepository |
| Removes a campsite and cleans up its lotteries, waitlist entries, reservations, and images | CampsiteRepository, LotteryRepository, ReservationRepository, ImageService, Rating |
| Removes a profile or campsite owner, along with their campsites | UserRepository, CampsiteRepository |
| Provides all uploaded images (filtered by campsites, profiles, or all) and removes an image | ImageService, Campsite, User |
| Provides all notifications, and only owner-to-entrant messages when filtered | Notification, NotificationRepository |
| Lets an admin use the app as an owner or entrant | User |
| Changes a campsite’s lottery status, saves admin notes, and activates or cancels a booking | Lottery, LotteryRepository, Campsite, CampsiteRepository, ReservationRepository |

## AdminManageProfiles
| Responsibility | Collaborators |
| -------- | -------- |
| Displays entrant and campsite owner profiles as a scrollable list | AdminController |
| Has a search bar for name or email | AdminController |
| Has a filter for status (active or deactivated) | AdminController |
| Opens a profile's admin details when tapped | AdminProfileDetailsScreen |
| Allows an admin to review profile details and account status | AdminProfileDetailsScreen, User |
| Provides available profile-management actions | AdminController |

## AdminConversationDetailsScreen
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a selected conversation for admin review | AdminController, ConversationController |
| Shows conversation messages and participant information | AdminController, User |
| Returns to the admin logs or conversation list | AdminLogsScreen |

# Shared Models, Repositories, Services, and Components

## User
| Responsibility | Collaborators |
| -------- | -------- |
| Knows its device-based user ID | |
| Knows the user's name, email, and phone number | |
| Knows the URL of the user's profile image | |
| Knows whether the user has opted out of notifications | |
| Knows its roles: entrant(default), campsite owner, admin | |
| Validates that name is not empty and email/phone are well-formed | |
| Knows its account status (active, deactivated) and whether it is flagged | |

## Campsite
| Responsibility | Collaborators |
| -------- | -------- |
| Knows its name, location, maximum occupancy, and average rating (summary info) | |
| Knows its description, amenities, tags, price, promo image, rules, and cancellation policy | |
| Knows its owner | User |
| Knows which dates are available and which are already booked | Reservation |
| Knows its currently active lottery, if any | Lottery |
| Checks whether it matches a filter of location, date range, and number of guests | CampsiteSearchController|
| Recalculates its average rating when a rating is added or changed | Rating |
| Knows its listing status (pending, approved, hidden, rejected) and its admin notes | |

## WaitlistEntry
| Responsibility | Collaborators |
| -------- | -------- |
| Knows which entrant joined and which lottery it belongs to | User, Lottery |
| Knows when the entrant joined | |
| Knows its result: WAITING, WON, LOST, DECLINED, or RESERVED | |
| Allows itself to be removed only while the lottery registration is open | Lottery |
| Allows a WON entry to be declined or reserved only during the booking period | Lottery |

## Reservation
| Responsibility | Collaborators |
| -------- | -------- |
| Knows the entrant, the campsite, and the lottery it came from | User, Campsite, Lottery |
| Knows the reserved dates and number of guests | |
| Knows its status: ACTIVE, CANCELLED, REJECTED, or COMPLETED | |
| Records that the entrant accepted the campsite rules and policy | Campsite |
| Decides whether it is active or past based on today's date | |
| Allows cancellation only while it is ACTIVE | |

## Rating
| Responsibility | Collaborators |
| -------- | -------- |
| Knows the entrant, the campsite, and the star value | User, Campsite |
| Validates that the value is a whole number from 1 to 5 | |
| Ensures one rating per reservation ID | ReservationRepository |
| Knows the entrant, the campsite, and the review text | User, Campsite |
| Stores the review associated with a campsite rating | Campsite |
| Allows a review to be displayed in the campsite details screen | Campsite, CampsiteRepository

## Notification
| Responsibility | Collaborators |
| -------- | -------- |
| Knows who sent it, who receives it, what it says, and when it was sent | User |
| Knows its kind (whether it’s a lottery result, reservation update, owner message), so it can be filtered | |
| Knows whether it has been read | |
| Is created when something changes (lottery win or loss, reservation being confirmed, etc.) | Lottery, Reservation |
| Is not delivered if the recipient has turned off notifications | User |
| Can be listed in full, or only owner-to-entrant messages, for admin review | NotificationRepository |
| Knows which campsite and which lottery or reservation it is about | Campsite\
| **Future Implementation:** The notification data will support Android push notifications through Firebase Cloud Messaging (FCM), planned for the final checkpoint. | Firebase Cloud Messaging (planned) |

## Lottery
| Responsibility | Collaborators |
| -------- | -------- |
| Knows how many winners to pick | LotteryDrawService |
| Keep the lottery details: which campsite(s), signup period, booking period, number of winners | Campsite |
| Let the owner change the lottery details | LotteryRepository |
| Let an entrant join the waitlist, if the lottery is open and not full | WaitlistEntry, User |
| Let an entrant leave the waitlist | WaitlistEntry |
| Pick the winners at random when signup ends | WaitlistEntry |
| Record who won and who lost, and tell them | WaitlistEntry, Notification |
| Show winners the dates they can book, and the campsite choices if there are several | Campsite, Reservation |
| Let a winner decline, and end the lottery when the booking period is over | Reservation, WaitlistEntry |
| Give the owner the list of people on the waitlist | WaitlistEntry, User |
| Be closed or removed when its campsite or owner is removed | AdminController, CampsiteRepository |
| Knows its status (open, upcoming, closed), which an admin can change | AdminController |

## UserRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'users' collection in Firestore | |
| Gets the user for this device, or creates a new one on first launch | User |
| Saves profile changes and the notification opt-out setting | User |
| Deletes the user along with their waitlist entries and profile image | LotteryRepository, ImageService |
| Gets all users, searched by name or email and filtered by status; updates account status; deletes a user | User, AdminController |

## CampsiteRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'campsites' collection in Firestore | |
| Gets one campsite by its ID | Campsite |
| Queries campsites by keyword, location, date, and number of guests & only returns APPROVED campsites | Campsite |
| Saves a rating and updates the campsite's average rating in one transaction | Rating, Campsite |
| Removes ratings and reviews when a campsite is removed | Rating |
| Gets all campsites, searched by keyword and filtered by listing status; updates listing status and admin notes; deletes a campsite | Campsite, AdminController |

## LotteryRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'lotteries' collection and its 'entries' subcollection in Firestore | |
| Gets a lottery and the campsites it includes | Lottery, Campsite |
| Adds a waitlist entry in a transaction so the waitlist cap is never exceeded | WaitlistEntry |
| Removes a waitlist entry | WaitlistEntry |
| Gets all waitlist entries for a user | WaitlistEntry |
| Updates an entry's result (WON, LOST, DECLINED, RESERVED) | WaitlistEntry |
| Updates a lottery's status; removes all lotteries and waitlist entries for a campsite | Lottery, WaitlistEntry, AdminController |

## FirestoreLotteryRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the lotteries collection and its entries subcollection in Firestore | Lottery, WaitlistEntry |
| Retrieves lotteries and their campsite information | Lottery, Campsite |
| Adds and removes waitlist entries | WaitlistEntry |
| Retrieves entries for a lottery or user and updates entry results | WaitlistEntry |

## ReservationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'reservations' collection in Firestore | |
| Saves a reservation in a transaction, only if every chosen date is still free | Reservation, Campsite |
| Gets a user's reservations, split into active and past | Reservation |
| Sets a reservation to CANCELLED and frees its dates | Reservation, Campsite |
| Gets reservations for a campsite or user; updates a reservation's status; removes all reservations for a campsite | Reservation, AdminController |

## FirestoreReservationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the reservations collection in Firestore | Reservation |
| Saves reservations and checks that the selected dates are still available | Reservation, Campsite |
| Retrieves reservations for a user or campsite | Reservation |
| Updates reservation status and removes reservations for a campsite | Reservation |

## NotificationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the 'notifications' collection in Firestore | |
| Saves a notification for a recipient after checking the recipient's notification opt-out setting | Notification, User |
| Gets a user's notifications newest first, and listens for new ones | Notification |
| Marks a notification as read | Notification |
| Gets all notifications and messages, searched by user or campsite and filtered by date | Notification, AdminController |
| Supports Android push notifications through Firebase Cloud Messaging (FCM) using the notifications records stored in Firestore | Firebase Cloud Messaging (FCM), sendPushNotification Cloud Function |

## FirestoreNotificationRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Connects to the Firestore notifications collection | |
| Saves new notification records to Firestore | Notification |
| Maintains a local observable list of notifications retrieved from Firestore | Notification |
| Retrieves notifications for a specific recipient, ordered newest first | Notification |
| Retrieves notifications sent by a specific user, ordered newest first | Notification |
| Listens for real-time changes to a user's notifications, including additions, modifications, and removals | Notification |
| Updates a notification's read status in Firestore | Notification |

## MessageRepository
| Responsibility | Collaborators |
| -------- | -------- |
| Sends and stores private messages | FirebaseFirestore, Notification |
| Sends notifications for new messages | NotificationRepository |
| Retrieves and monitors conversation messages | FirebaseFirestore, Notification |
| Retrieves all messages for a user or admin | FirebaseFirestore, Notification |
| Combines, removes duplicates, and sorts messages | Notification |
| Stops listeners and handles errors | FirebaseFirestore |


## CampsiteSearchController
| Responsibility | Collaborators |
| -------- | -------- |
| Search campsites | CampsiteRepository|
| Filter by location, date, and number of guests | CampsiteRepository |
| Provide the filtered list with summary info including name, location, maximum occupancy, and rating | Campsite |
| Provide campsite details, including from a scanned QR code | Campsite, QRCodeService |
| Save a rating for a campsite | Campsite, CampsiteRepository |

## ProfileController
| Responsibility | Collaborators |
| -------- | -------- |
| Update name, email, and phone | User, UserRepository |
| Identify the user by device, with no username or password | User, UserRepository |
| Upload or replace the profile image | ImageService |
| Delete the profile | UserRepository, ImageService |
| Save the notification opt-out setting | User|
| Show the app policy and guidelines | |

## ImageService
| Responsibility | Collaborators |
| -------- | -------- |
| Uploads a profile image to Firebase Storage and returns its URL | User, UserRepository |
| Deletes a user's profile image when the image is replaced or the profile is deleted | UserRepository |
| Loads an image from its URL for display | |
| Gets all uploaded images, filtered by type, and deletes any image | User, Campsite, AdminController |

## QRCodeService
| Responsibility | Collaborators |
| -------- | -------- |
| Generates a unique QR Code for each campsite | Campsite |
| Saves a QR code image to the device gallery | |
| Shares a QR code image through the device's share options | |
| Reads a scanned QR code and returns the campsite ID | Campsite |

## LotteryDrawService
| Responsibility | Collaborators |
| -------- | -------- |
| Finds lotteries whose registration period has ended and that have not been drawn | Lottery, LotteryRepository |
| Randomly picks the set number of winners from the waitlist | Lottery, WaitlistEntry |
| Marks each entry WON or LOST and moves the lottery to its booking stage | WaitlistEntry, LotteryRepository |
| Notifies winners and losers | Notification, NotificationRepository |

## FcmTokenManager
| Responsibility | Collaborators |
| -------- | -------- |
| Retrieves and manages the device Firebase Cloud Messaging token | Firebase Messaging, UserRepository |
| Registers or updates the token for the signed-in user | User, UserRepository |
| Keeps the user notification token available for push notifications | MyFirebaseMessagingService |

## MyFirebaseMessagingService
| Responsibility | Collaborators |
| -------- | -------- |
| Receives Firebase Cloud Messaging push messages | FcmTokenManager, Notification |
| Handles incoming notifications | Notification |
| Displays a system notification when a push message is received | Notification |

## MainActivity
| Responsibility | Collaborators |
| -------- | -------- |
| On app launch, identifies the user by device and loads, creates or blocks based on their profile | ProfileController, UserRepository |
| Provides bottom navigation: Browse, My Lotteries, Reservations, My Campsites, Profile | AppNavigation, Routes, Appbottombar |
| Verifies Admin status before opening the admin screens | Admin |
| Shows a My Campsites tab for campsite owners | OwnerCampsites |

## StatusBadge
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a status label inside a rounded badge | |
| Accepts status text and display customization | |
| Make status labels look consistent throughout the app | None |

## ConfirmDialog
| Responsibility | Collaborators |
| -------- | -------- |
| Displays a confirmation message and dialog title | |
| Provides Confirm and Cancel actions | |
| Calls the selected action when the user presses Confirm or Cancel | |

## AvailabilityCalendar
| Responsibility | Collaborators |
| -------- | -------- |
| Displays campsite availability and booked dates in a calendar | Campsite, Reservation |
| Allows date selection where the calling screen supports reservations | ReservationScreen, ReservationController |



