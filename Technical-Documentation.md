# Technical Documentation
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
- Search events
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
Presented after pressing the `filters` button on the <a href="searchView">SearchView</a> where users can choose to filter by tag(s), district, zipcode, 

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventDetailViewController">

### EventDetailViewController.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="searchResultViewController">

### SearchResultViewController.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventTabBarController">

### EventTabBarController.swift
Where controller instance is created and passed to children view controllers.
A protocol called ControllerDelegate, which requires view controllers that implement it to have an optional instance of the <a href="#controller">Controller</a> class, is declared in this file.

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventViewController">

### EventViewController.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventNavController">

### EventNavController.swift
Implementation of EventNavController is solely to pass the <a href="#controller">controller</a> instance to its child view controller.

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="views">

## Custom Views
<a name="searchView">

### SearchView.swift
Originally, the implementation of SearchView was in the <a href="#homeViewController">HomeViewController</a>, but was moved to its own class for code cleanliness and readability. SearchView offers a list of recent searches, as well as a way to set filters for your search.

Purposes:
- Show previous filter queries that are intractable to research with filters
- Segue to <a href="#searchResultsViewController">SearchResultsViewController</a> to show events sorted by date

Known bugs, if any:
- Constraint issues
- Recent search cell deletion issue

### FeaturedCollectionViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventCollectionViewCell">

### EventCollectionViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="eventTableViewCell">

### EventTableViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="TagCollectionViewCell">

### TagCollectionViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="recentSearchesTableViewCell">

### RecentSearchesTableViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="messageTableViewCell">

### MessageTableViewCell.swift
Description of file

Purposes:
- List of file purposes

Known bugs, if any:
- List of known bugs

<a name="dropDownTextField">

### DropDownTextField.swift


<a name="modelControllers">

## Model Controllers

<a name="model">

## Models


<a name="helpers">

## Helpers
