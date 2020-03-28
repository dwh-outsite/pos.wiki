# API design and Workflow

The POS application will consist out of two parts: the client application (Electron app) and the server application (Django app).

## Terminals
The client software can be run from any location (with a connection to the server). On start, a terminal needs to be registered. This can be done by entering a "code" that can be generated in the admin area. The admin area has the ability to crud terminals (with a name and other relevant properties).

## Products
Products can be managed through the admin area. Products can be placed in product categories. 

The terminals can retrieve products via the API. The idea is that category switching and searching get done on the client side, since the data is relatively static. Periodic updates can be done to ensure new products and changes to existing products are made visible on the client. Can optionally also be done using sockets, or only by pressing a manual update button.

## Sessions
Once a terminal is configured (has to be done once, see [terminals](#terminals)), a session opening screen is shown on the terminal every time it starts. Users have to enter their name and select the correct event (see [events](#events)). Once they press the next/start button the main POS screen for active sales will be shown.

This screen will feature a button to close the session as well. The closing user has to enter their name, as well as the total amounts of the PIN terminals (currently haven't thought out how to make this more generic than just two fixed inputs (specific to our case)). When the user presses close, a ticket is printed with all totals.

## Orders
New order when no sessions is active gets denied.

- custom lines
- store price of line

## Events
Events can be managed through the admin area. Events can be retrieved by the client using the API. Examples of events are: EatingOUT, movie night, Outsite, MIXUP, etc.

## Payment Methods
Payment methods can be managed through the admin interface. For now, these payment methods will be very trivial and have no special behavior. They are only used to see what money went were (PIN, cash, staff, etc.).