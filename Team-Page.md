### The Teams Page allows users to view, edit, and manage their saved Pokémon teams.

***

## Key Features
### View Saved Teams

Displays all teams that have been saved using the Home Page.

Each team includes:

* A list of Pokémon with their names and images.

* A Delete Button to remove a team.

***
### Edit Pokémon

Allows users to modify the details of individual Pokémon in a team.

By pressing the 'Edit' button, users can:

* Edit the name of the Pokémon.

* Update the image URL.

* Changes are saved directly to the database and reflected on the UI.

***
### Delete Teams

Teams can be deleted entirely with a single click.

This action removes the team both locally and from the mongoDB database.
***

### Technical Notes
Backend Integration: Teams are fetched from and saved to a RESTful API hosted locally (http://localhost:4000).

State Management: useState and useEffect are used for managing teams and lifecycle events.

UI Components:
* React-Bootstrap: Used for modals, cards, buttons, and forms.

* Axios: Handles HTTP requests for CRUD operations.