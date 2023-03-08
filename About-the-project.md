## Goals

The main goal is to ease the process of organizing charity events. This application is mainly focused on charity events that imply gathering some objects(clothes, games, devices, toys, etc.) and donating them to other people.

Especially on a higher scale, when there are a lot of people involved, keeping track of which objects should belong to whom becomes unwieldy. This small application aims to mitigate such problems, by providing a way to organize and quickly search for items within a charity event.

## Requirements

The main user needs are:

- organize charity events
- assign objects that are to be donated to people

Functional requirements:

- the user should be able to log in in order to organize charity events
- the user should be able to create and inspect charity events
- the user should be able to see all their charity events along with their objects and donees involved
- the user should be able to add objects that are to be donated within a charity event
- the user should be able to add people whom objects will be donated to

Non-functional requirements:

- every page should load fast(1-2 seconds)
- the user should be provided with feedback at the end of each action they perform(e.g. adding an object, assigning some products to a donee)

## High-level design

![hld](https://user-images.githubusercontent.com/36248290/223652258-208a8d82-9912-4430-a729-ae14716597cd.png)

The main workflows are:

- adding objects within a charity event
- adding donees within a charity event
- assigning objects to donees

## Low-level design

The application will be multi-tenant.

Since the application is not very complex in terms of entities involved, a document database(such as MongoDB) could be used. All the charity event’s data(event information, objects, donees) could be stored in one place and retrieved at once.