================================================================================================

## **PAGE VIEW**

================================================================================================

# Navigation and Controls

[Home Page](https://spofifyapp.netlify.app/)

In the `RootLayout`, we have the:

- **SideBar**:

  - On mobile, there is an action bar button that toggles the sidebar.
  - On desktop, a fixed-position navbar is available that toggles its width.

- **Audio Bar**:
  - Located at the bottom of the screen, the music bar is always visible.
  - Its controls become active only once you load a season. If no season is selected, it will display "_Empty_" to indicate that there are no seasons selected.
  - Placing these components in the `RootLayout` allows them to maintain their state between page loads.

# Home Page

On the home page, you will find a carousel featuring a small selection of the latest shows in a preview format. The carousel includes basic functionality, such as next and previous buttons, along with links to each show. Below the carousel, there are three preview cards showcasing the latest updated shows.

----
# [Next](Shows-Page)