| **Event**|  
-- | --
| **Responsibilities**| **Collaborators**|
| Store and manage event details (name, description, location, date, time). | Organizer |
| Generate and manage unique QR codes for event check-ins. | QRCodeGenerator |
| Track and update real-time attendance. | FirebaseService |
| Generate unique promotion QR codes linking to the event. |  



| **Organizer** |  
-- | --
| **Responsibilities**| **Collaborators**|
| Create and manage events. | Event |
| Upload event posters. | NotificationService |
| Send notifications to attendees. | FirebaseService |
| View attendee check-in data and statistics |  
| Share event QR codes. |  



| **NotificationService**|  
-- | --
| **Responsibilities** | **Collaborators**|
| Send push notifications to attendees. | Organizer |
| Manage notifications for event updates and alerts. | Attendee |


| **Attendee**|  
-- | --
| **Responsibilities** | **Collaborators** |
| Scan QR codes to check into events. | QRCodeScanner |
| Upload and manage profile pictures. | FirebaseService |
| Update personal information. | NotificationService |
| Receive notifications from event organizers. | 



| **QRCodeGenerator**|  
-- | --
| **Responsibilities**| **Collaborators**|
| Generate QR codes for events. | Event |
| Generate promotional QR codes for events. |    



| **GeolocationService** |  
-- | --
| **Responsibilities** | **Collaborators** |
| Verify the physical presence of attendees at the event location. | QRCodeScanner |
| Provide location data for check-in validation. |



| **QRCodeScanner** |  
-- | --
| **Responsibilities** | **Collaborators** |
| Scan QR codes and validate event check-ins. | Attendee |
| Optionally verify attendee location via geolocation. | Event |
|   | GeolocationService |
