Community Calendar iOS individual file explanation

## Quick Navigation
1. <a href="#viewControllers">View Controllers</a>
1. <a href="#views">Custom Views</a>
1. <a href="#modelControllers">Model Controllers</a>
1. <a href="#models">Models</a>
1. <a href="#helpers">Helpers</a>

<a name="viewControllers">

## View Controllers
<a name="homeViewController">

### HomeViewController.swift
First view that the user sees, contains table and collection views to display events as well as a search bar to search for events. This view controller also contains an instance of <a href="#searchView">SearchView</a>.

Purposes:
- Initial view controller
- Fetches events from <a href="#controller">controller</a>
  - Timer variable created to periodically fetch events
- Delegate and datasource of `featuredCollectionView`, `eventCollectionView`, and `eventTableView`
- Filter `eventCollectionView`, and `eventTableView` based on currently selected date button
- Segue to <a href="#searchResultsViewController">SearchResultsViewController</a> to show all events when pressing `See all` button
- Fetch events based on search terms and other filters passed from<a href="#filterViewController"> FilterViewController</a>.
- Custom segue animation to <a href="#filterViewController">Filter View Controller</a>

Known bugs:
- Once events are pulled, todayTapped(_:) is called, causing whatever tab user was on to be switched to today
- Occasionally, both the table view and collection view buttons are selected

<a name="loginViewController">

### LoginViewController.swift
When tapping the login tab, the log in prompt is immediately displayed to the user. The view controller is meant to show the user's profile, once implemented. At the current time, when logged in, the view controller shows the user's name and profile picture, as well as a log out button.

Purposes:
- Log user in using safari webpage, hosted on Auth0 (same website for Web and Android) and switch log in to profile
- Fetch user's data and display it as the profile page
- Log user out and switch profile to log in

Known bugs:
- Log in prompt can pop up twice if safari webpage takes too long to load

<a name="filterViewController">

### FilterViewController.swift
Presented after pressing the `filters` button on the <a href="#searchView">SearchView</a> where users can choose to select filters by tag(s), district, zipcode, or date. Users can then choose apply the filters, clear them, or cancel.

Purposes:
- Contains `selectedTagsCollectionView` and `suggestedTagsCollectionView` to select tags
- Creates a <a href="#Filter">Filter</a> instance
- When cancel button is pressed, filter is set to nil
- When clear button is pressed, tags, district, zipcode, and date filters are set to nil in filter object to preserve search term.
- When `districtTextField` is tapped, an instance of `UIPickerView` and `UIButton` is shown to user to select district
- When `dateTextField` is tapped, two instance of `UIDatePicker` and one instance of `UIButton` are shown to user to select date range.
- Contains instance of <a href="#controller">Controller</a> to fetch array of tags

Known bugs, if any:
- List of known bugs

<a name="eventDetailViewController">

### EventDetailViewController.swift
Shows relevant event information in more detail than cells. Displays full title, location, date, description, and allows user to rsvp to the event. Also allows user to open in the maps application, and if user is rsvp'd, they can add to the calendar.

Purposes:
- Display event's full title
- Display event's full address and date
- Display event's full description
- Contains button to RSVP or unattend event
- Uses <a href="controller">Controller</a> to fetch list of user's RSVP event IDs to compare to event's ID
- Contains button to open event's address in apple maps
- Contains button to add event to apple calendars, shown if user is RSVP'd

<a name="searchResultViewController">

### SearchResultViewController.swift
Presented when search button (on device keyboard) or enter (on mac keyboard with simulator) to display result of search to user.

Purposes:
- Show most relevant filter on top of screen i.e. "SEARCHED by term 'hello'"
- Display events filtered by <a href="#filter">Filter</a> instance passed from HomeViewController
- Toggle results between table and collection view

<a name="eventTabBarController">

### EventTabBarController.swift
Where controller instance is created and passed to children view controllers.
A protocol called ControllerDelegate, which requires view controllers that implement it to have an optional instance of the <a href="#controller">Controller</a> class, is declared in this file.

Purposes:
- Create and pass <a href="#controller">Controller</a> instance to child view controllers, rather than using singleton

<a name="eventViewController">

### EventViewController.swift
Not yet implemented.

Purposes:
- List file purposes

Known bugs, if any:
- List known bugs, remove if none

<a name="eventNavController">

### EventNavController.swift
Implementation of EventNavController is solely to pass the <a href="#controller">controller</a> instance to its child view controller.

Purposes:
- Pass instance of <a href="#controller">controller</a> to child

<a name="views">

## Custom Views
<a name="searchView">

### SearchView.swift
Originally, the implementation of SearchView was in the <a href="#homeViewController">HomeViewController</a>, but was moved to its own class for code cleanliness and readability. SearchView offers a list of recent searches, as well as a way to set filters for your search.

Purposes:
- Show previous filter queries that are intractable to re-search with filters
- Segue to <a href="#searchResultsViewController">SearchResultsViewController</a> to show events sorted by location
- Segue to <a href="#filterViewController">FilterViewController</a> to add filters to <a href="filter">Filter</a> instance

Known bugs, if any:
- Constraint issues
- Recent search cell deletion causes crash

### Cells
FeaturedCollectionViewCell.swift, EventCollectionViewCell.swift, EventTableViewCell.swift, TagCollectionViewCell.swift, RecentSearchesTableViewCell.swift, MessageTableViewCell.swift
`TableViewCell` or `CollectionViewCell` built to meet UX designer's design specs

Known bugs, if any:
- RecentSearchesTableViewCell deletion causes crash

<a name="dropDownTextField">

### DropDownTextField.swift
Custom implementation to draw drop down arrow as well as line under textField to meet UX designer's design specs

<a name="modelControllers">

## Model Controllers

<a name="controller">

### Controller.swift
Controller contains public functions that access the private instances eventController and searchController.

Purposes:
- Access eventController to getEvents, fetchTags, checkUserRsvps, rsvpToEvent
- Download images with fetchImage function and uses notification pattern to send <a href="imageNotification">ImageNotification</a> object to listeners
- Access searchController to save, loadFromPersistantStore, clearSearches, and remove

<a name="eventController">

### EventController.swift
Fetches information from backend graphql server, using custom predefined queries and mutations

Purposes:
- Fetch events from backend
- Fetch tags from backend
- Fetch users's rsvp'd event id's with userId in header
- RSVP user to event with userId in header and eventId

<a name="searchController">

### SearchController.swift
Fetches and saves previous searches (<a href="filter">Filter</a> objects) from/to userdefaults.

Purposes:
- Fetch <a href="filter">Filter</a> list from userDefaults
- Append <a href="filter">Filter</a> to filter list and save to userDefaults
- Clear all <a href="filter">Filters</a> saved in userDefaults
- Remove single <a href="filter">Filter</a> from filter list in userDefaults

<a name="models">

## Models

<a name="coreDataModel">

### Community_Calendar.xcdatamodeld
Not yet implemented

<a name="event">

### Event.swift
Used to make a modifiable object from backend-returned data

Purposes:
- Create event object from `GetEventsQuery.Data.Event` object returned from graphql call to getEvents
- Contains id, title, description, images, startDate, endDate, creator, profileImageURL, rsvps, urls, locations, tags, and ticketPrice

<a name="location">

### Location.swift
Used to make a modifiable object from backend-returned data

Purposes:
- Create location object from `GetEventsQuery.Data.Event.Location` object returned from graphql call to getEvents
- Contains longitude, latitude, name, state, city, streetAddress, streetAddress2, and zipcode

<a name="tag">

### Tag.swift
Used to make a modifiable object from backend-returned data

Purposes:
- Create tag object from `GetEventsQuery.Data.Event.Tag` object returned from graphql call to getEvents
- Contains title and id

<a name="filter">

### Filter.swift
Used in <a href="#controller">Controller</a> call to get events by filters

Purposes:
- Created in <a href="homeViewController">HomeViewController</a> and used when searching to get specified events from backend
- Contains index (search terms), tags, location, zipCode, ticketPrice, dateRange

<a name="imageNotification">

### ImageNotification.swift
Created when <a href="#controller">Controller</a>'s fetchImage function is called. Uses notification pattern to send image to listeners.

Purposes:
- Send image to listeners after finished downloading
- Contains imageURL to verify that image is correct and UIImage

<a name="cache">

### Cache.swift
To save images in dictionary for easy access. Promotes speed and efficiency.

Purposes:
- Save images so that they are not downloaded multiple times
- Fetch images quickly using <a href="#controller">Controller</a> object

<a name="customPushAnimator">

### CustomPushAnimator.swift
Custom push segue animation used to imitate modal segue, but keep tab bar on screen. Must be used with UINavigationController

Purposes:
- Imitate modal segue
- Keep tab bar on highest z-index
- Used when segueing from <a href="#homeViewController">HomeViewController</a> to <a href="#filterViewController">FilterViewController</a>

Known Bugs:
- Cannot swipe to dismiss (Not so much of a bug as a potential future feature)

<a name="customPopAnimator">

### CustomPopAnimator.swift
Custion animation used to pop view controller off of navigation controller stack. Imitates modal segue, but keep tab bar on screen. Must be used with UINavigationController

Purposes:
- Imitate modal segue's dismiss
- Keep tab bar on highest z-index
- Used when segueing from <a href="#filterViewController">FilterViewController</a> to <a href="#homeViewController">HomeViewController</a>

<a name="helpers">

## Helpers
