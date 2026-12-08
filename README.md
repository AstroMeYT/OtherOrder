# OtherOrder
OtherOrder is an ordering system for local food-based businesses. It provides an easy-to-use frontend, along with a server backend for businesses. It includes an editable menu, custom order entries, and code confirmation to make sure you get the right order.

## Frontend
The frontend is an easy-to-use interface for cutomers. It allows making orders, searching the menu, and sending the order to the server. It receives the menu once asked for from the server at the business. All connections run over WebSocket.

## Backend
The backend is an AIO program that can run in the web. It handles all of the WebSocket connections and FIFO-ordered orders. It shows an easy-to-click touchscreen-friendly screen to easily see and clear orders. It also has an edit button to edit the menu through the basic editor.

## Menu Syntax
The menu syntax is really very easy. Here is what it looks like:
```
<item name>||<category>||<price without symbols>
```
The item name is what will show for the user when ordering. The category is for filtering the results on the frontend. The price must be formatted ```3.99``` rather than ```$3.99``` to work correctly.
