Software Requirements Specification
for
Airplane Ticket Reservation System
Prepared by:
Zarin Tasnim Roshni, 2021627642
Minhajul Islam, 1721528042
Rafin Hassan, 2021099642
Ismail Mobin Choudhury, 2012864642
Ahnaf Tahomid, 1831920642
North South University
Software Engineering(CSE327)
22 August 2023
1
Contents
1 Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2 Overall Description 5
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3 Requirements 8
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
Appendices 15
A Glossary 16
2
Chapter 1
Introduction
Booking a flight online can be a challenging or confusing procedure for many
people. Our System aims to provide an user-friendly,transparent and efficient
platform to search for flights, make bookings, manage reservations, and access
related services in order to make life easier for people.
1.1 Purpose
The goal is to create an user-friendly and streamlined website where users can
easily search flights, make reservations, manage bookings and compare flights
based on price and other customer ratings. Users will be able to select their
preferred seats and be notified of important reminders such as their booked
flights, delays,cancellation notifications and payment confirmations. The user
can also leave feedback about the flight they have booked in order to help other
customers to make educated decisions about their bookings.The system would
make it easier for new airlines to enter the market and compete with established
carriers
1.2 Intended Audience
• Developers
• Project Testers
• Marketing Department
1.3 Intended Use
• Developers:
Developers responsible for designing, coding, testing and deploying the system
need a deep understanding of the system’s technical requirements.
Chapter 1: Introduction 3
• Project Testers:
Project Testers will use this SRS as a guide to test the system more efficiently
and effectively.They will also get an idea of where to look for bugs.
• Marketing Department:
Marketing professionals will use the SRS to get an understanding of the system’s
features and then promote the system’s benefits to potential passengers
and clients.
1.4 Product Scope
Basically this web application is for everyone who wants to go to another place
or country of the world.Also to get rid of fake air ticket agency.This web application
will make strong the aviation sector of our country which will increase the
economic growth.
Benefits of this web application :
• User can Login and Register.
• User can search for flights by origin, destination, date, and time.
• User can view flight schedules and and compare fares from various airlines.
• User can filter flights based on price and duration
• User can book one-way and round-trip flights.
• User can choose from a variety of seating options and fare classes.
• User can book for multiple people.
• User can pay for tickets through online banking or mobile banking.
• User can make changes or cancellations to reservations.
• User will get important notifications via email.
• User can leave feedback and reviews about the website and the flights.
Objective of our web application is to :
• Give fast and easy-to-use online airplane ticket booking service to the travelers.
Chapter 1: Introduction 4
• Help travellers make the best decision when booking.
Goal :
• Designing a user-friendly interface that is easy to navigate and use.
• Developing a system that can store and process flight schedules and fares
from all major airlines.
• Meeting the needs of passengers, airline staff, travel agents, and other businesses.
1.5 Risk Definition
• Too many server request is not controllable for the server.
• Too much user at a same time can cause server traffic.
• For unstable network connection, the booking confirmation or the cancelling
confirmation or the payment confirmation will not complete.
5
Chapter 2
Overall Description
We are going to build a web based application that will provide fast and less
time to reserve an airplane ticket,the users who are basically wants to travel
to other country of the world.It will be a common platform for service takers
(the passengers) and service provider (airlines company, airline staffs, agents
and online banking service provider).The project will be developed using a variety
of technologies, including CSS,HTML, MySQL,Bootstrap Framework, React
Framework and PHP.
2.1 User Classes and Characteristics
This system will be designed to meet the needs of all users, and it will be easy to
use and navigate.This system will provide proper guidelines from this application.
• User can be passengers
• User can be airline staff
• User can be travel agents
• User can be business company
• User can be online/mobile banking company
2.2 User Needs
Passenger :
• Passengers need this system that is easy to use and navigate
Chapter 2: Overall Description 6
• Passengers need this system that allows them to search for flights by origin,
destination, date, and time.
• Passengers need this system that allows them to view flight schedules and
fares.
• Passengers need this system that allows them to book one-way and roundtrip
flights.
• Passengers need this system that allows them to choose from a variety of
seating options and fare classes.
• Passengers need a system that allows them to pay for tickets online or by
phone.
• Passengers need a system that allows them to make changes or cancellations
to reservations.
Airline Staff:
• Airline staff need this system that is secure and reliable.
• Airline staff need this system that allows them to manage reservations.
• Airline staff need this system that allows them to track payments.
• Airline staff need this system that allows them to handle customer inquiries.
Travel Agents/Airline Companies:
• They need this system that is easy to integrate with their own software.
• They need this system that allows them to book flights for their clients.
• They need this system that allows them to compete with online travel agencies.
• They need this system to get customer feedback
2.3 Operating Environment
Operating environment for the Airline Ticket Reservation System is as listed
below.
• Operating system: Any kind of OS which supports browsing the internet.
Chapter 2: Overall Description 7
• Database: MySQL
• Platform:
– Front-End:HTML, CSS, Bootstrap Framework, React Framework
– Back-End:PHP
2.4 Constraints
• We have to develop the website in 6 to 8 weeks.
• We have to develop using PHP,HTML,CSS
• The system needs to work on user’s operating system like Windows.
2.5 Assumptions
• Users can read and write English.
• Users have devices that support internet service.
• Users have internet connection.
• Users are familiar with web browsing and can interact with website.
8
Chapter 3
Requirements
3.1 Functional Requirements
1. As a traveler
I want to easily reserve and book air tickets and checking flight schedules
so that,I can plan my trip conveniently.
• When I enter passenger names, the system should validate that each
name consists of a first name and a last name, and it should not accept
incomplete or invalid names.
• The contact number field should only accept valid phone numbers in a
recognized format, with appropriate error messages for invalid entries
• The address field should accommodate necessary information and not
exceed a reasonable character limit.
• After entering the passenger details, the system should display the number
of passengers and their information for my review before proceeding.
• The system should provide clear error messages and guidance in case I
encounter any issues during the reservation or payment process.
• The seat selection process should be visually appealing and user-friendly,
clearly indicating available and occupied seats.
• In case I need to change my travel dates or flight, I should have the
option to modify or cancel my booking, with clear instructions on how
to proceed.
Chapter 3: Requirements 9
2. As a traveler
I want to be able to cancel my air ticket reservation in a straightforward
manner, ensuring a hassle free experience and clear communication of refund
policies
so that,I can cancel my trip conveniently.
• Given that I have a confirmed flight booking, when I log in to my account
on the airline’s website, I should be able to access a dedicated section for
managing my bookings.
• Within the booking management section, I should see an option to “Cancel
Flight” next to the relevant reservation.
• When I click the “Cancel Flight” option for my reservation, I expect to see
a confirmation message informing me that my flight cancellation process
has been initiated.
• The confirmation message should clearly state that I will receive an email
with further details and information about the cancellation process.
• Upon cancellation, I expect to receive an email that outlines the refund
policies, including any applicable fees, refundable amount, and the timeframe
within which I can expect to receive the refund.
• If my ticket is non-refundable, the email should clearly state this and
provide any potential options for using the value of the ticket towards
future travel.
• The cancellation process should allow me to cancel my flight within a reasonable
time frame before the scheduled departure. The system should
prevent cancellations past this deadline.
• If my ticket is refundable, I expect the airline to process the refund within
the specified timeframe mentioned in the cancellation email.
• The refund should be processed through the same payment method I
used for the original booking.
• In the event of any issues or delays related to the cancellation or refund
process, the airline should send me timely updates via email or text,
ensuring that I am kept informed.
• If there are cancellation fees associated with my ticket, they should be
clearly communicated during the cancellation process, and the system
should display the adjusted refund amount after deducting these fees.
Chapter 3: Requirements 10
• After cancelling my flight, I should be able to see the status of my cancellation
and the refunded amount within the booking management section
of the website.
3. As a traveler
I want to select my preferred seat during the booking process
so that, I can have a comfortable flight experience and also decide whether
to proceed with booking the flight if my preferred seats are unavailable.
• The user will be presented with a seat map showing available seats for
their selected flight.
• The seat map will clearly indicate occupied seats,available seats and user
- selected seats, which will be color coded.
• The user will be able to filter available seats based on criteria such as
window/aisle preference, proximity to front/back of the plane, and proximity
to exits.
• The user will be able to click on an available seat to select it. Once
selected, the seat should be highlighted and marked as "selected"
• The user should have the option to change or deselect their seat selection
before finalizing the booking.
• If the user does not find the preferred seats, the user should be able to
cancel the booking or check alternative flight that match with the user’s
preference.
4. As an administrator
I want to be able to login to a panel with my username and password
so that, I can effectively and efficiently manage flights, bookings, cancellations
and customer information.
• The user will be able to login using user name and password.
• Upon successful login, the administrator will be presented with a dashboard
displaying an overview of important information such as total
bookings, flight details etc
• The admin will be able to view and manage a list of upcoming flights,
including their departure and arrival times, destinations, and available
seats as well as view individual bookings, including passenger information,
seat assignments, and payment details.
Chapter 3: Requirements 11
• The admin will have the ability to add new flights, specifying details such
as flight number, origin, destination and departure time.
• The admin will be able to modify or cancel existing flights and bookings.
• The admin will be able to view and update customer information, including
contact details and booking history through the customer management
section.
5. As a traveler
I want to have a smooth and secure payment experience when reserving air
tickets
so that,I can easily and confidently complete my booking without any hassle.
• After providing all required passenger details, I have reached the payment
section of the reservation process.
• There will be payment option for online banking (credit/debit ) and
mobile banking (bkash,nagad etc) ,the traveler will enter valid payment
information.
• Then the system will validate the payment information and confirm its
accuracy and the system will display the total amount to be charged,
including taxes and fees.
• There will be an option to review the payment details before proceeding.
• Confirming the payment, the system will initiate the payment process.
Then the system will display a payment confirmation message or email
and the system will redirect me to a confirmation page displaying my
booking details.
• If the payment is declined by the payment gateway, for giving wrong pin
number or account number then the system will display an error message
indicating the payment failure.
• The error message will provide guidance on possible reasons for the failure.
6. As a traveler
I want to see the journey details of my destination route, the prices of
different airlines to compare, the time etc
so that, can select my desire ticket.
• The lowest price rate and highest price of the tickets will display.
Chapter 3: Requirements 12
• The transit route and duration, the name of international airport, the
departure time ,the name of different airline company will be able to see.
• There will be a filter option such as price, popularity of airline company
and shortest flight time.
7. As a traveler
I want to search flights
so that,I can plan my holidays accordingly
• Users can enter departure city, destination city, departure date, and return
date.
• Users can see a list of available flights that match given criteria.
• Users should be able to see detailed information such as flight duration,
layovers, aircraft type, and in-flight services
8. As a traveler
I want to manage my flight reservations
so that,I can modify flight times if needed, view detailed flight information.
• Users can see information about their flight, including departure and
arrival terminals, baggage allowance, and in-flight facilities
• If the user wants to change flight schedule, the system should present the
user available alternative flight times within a certain time window
• The system recalculates the total duration of the user’s journey and
confirms the change, showing price adjustments.
9. As a traveler
I want to receive timely notifications and alerts
so that, can stay informed about my upcoming flights and any changes.
• The user will get a booking confirmation notification on registered Email
and mobile number about the flight number, seat number, departure and
arrival times clearly indicating that the booking is confirmed.
• The user will get flight schedule change alert 24 hours before the original
departure time with the new timings and a clear explanation of the reason
for the change if there is a change to the departure or time.
• The user will get gate change alert at least 1 hour before the departure
time with the necessary direction.
Chapter 3: Requirements 13
• The user will get a reminder to complete the check-in process 24 hours
before the scheduled departure time of the flight.
• The user will get a flight cancellation notification with a clear statement
including options for rebooking or obtaining a refund when the booked
flight gets canceled.
• The user will get a notification alert when boarding for the flight is about
to begin with the specific information about the boarding gate and the
expected boarding time
• The user will get a notification when the flight is about to land about the
arrival gate and baggage claim area to ensure a smooth arrival process
10. As a traveler
I want to to provide feedback about my recent booking experience
so that, can understand user preferences, and enhance the overall user experience.
• The user will get a Feedback option on the dashboard after logging in to
the system.
• The user will get a user-friendly feedback form including fields for name,
contact information and flight details.
• The user will get a textbox area to provide detailed comments about the
experience
• The user will have an attachment option to submit video or image of any
misleading visuals.
• The user will get an option for submitting feedback anonymously
• The user will get a rating scale of 1 to 5 to represent the satisfaction
level.
• The user will get a confirmation notification on the window after successfully
submitting the feedback.
3.2 Non Functional Requirements
Performance:
• Response Time: The system shall respond to user interactions within a
maximum of 2 seconds under normal load conditions.
• Search Speed: Flight searches shall yield results within 5 seconds.
Chapter 3: Requirements 14
Security:
• Authentication and Authorization: Users shall be required to authenticate
using strong password policies, and access rights shall be granted based
on their roles and responsibilities.
• Data Security: All sensitive user data, including personal and payment
information, shall be stored in a secured database.
Usability:
• User-Friendly Interface: the user interface shall be intuitive and accessible,
allowing users of varying technical backgrounds to navigate the system
without difficulty.
• Consistency: The system’s layout, icons, and terminology shall be consistent
across all pages and sections.
Appendices
15
16
Appendix A
Glossary
SRS: A software requirements specification (SRS) is a comprehensive description
of the intended purpose and environment for software under development. The
SRS fully describes what the software will do and how it will be expected to
perform.