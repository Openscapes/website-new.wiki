## A note on the history of Openscapes events

Openscapes events used to live in a separate Quarto blog, hosted at [openscapes.github.io/events](https://openscapes.github.io/events/) ([GitHub repo](https://github.com/Openscapes/events)). We decided to integrate the events blog into the new [openscapes.org](https://openscapes.org/) Quarto site during the porting process. Now, all past and future events will be shared on the Events listing at [**openscapes.org/events**](https://openscapes.org/events.html).

Porting events from the original events blog to the new Openscapes website was relatively straightforward -- it involved copying (and slightly modifying) the [listing page](https://github.com/Openscapes/events/blob/main/index.qmd), as well as the [folder of events (`posts/`)](https://github.com/Openscapes/events/tree/main/posts) from the original [`events` repository](https://github.com/Openscapes/events/tree/main) to the [`website-new` repository](https://github.com/Openscapes/website-new). 

We had hoped to take down the original [openscapes.github.io/events](https://openscapes.github.io/events/) site and create redirects for all URLs to the new [openscapes.org/events](https://openscapes.org/events.html) posts. *However*, redirects didn't seem to work when the original site was decommissioned (e.g. going to <https://openscapes.github.io/events/posts/2023-05-08-reflections/> would result in a 404 error rather than redirecting to <https://openscapes.org/events/2023-05-08-reflections/>. For now, the original events site will remain live, but the [GitHub repo](https://github.com/Openscapes/events) notes that the site has been deprecated and directs visitors to the new [**openscapes.org/events**](https://openscapes.org/events.html) page.

## Events organizational structure

A roadmap of the **website-new** repo, indicating where all event-related files should live:

<img width="750" alt="Screen Shot 2023-06-28 at 4 57 07 PM" src="https://github.com/Openscapes/website-new/assets/43836046/fe538153-f80e-4f74-a5ba-1966be1fb900">

## Events listing page

[events.qmd](https://github.com/Openscapes/website-new/blob/main/events.qmd) generates the listing page, which is linked in the website's navbar (under the **Connect** dropdown):

<img width="750" alt="Screen Shot 2023-06-28 at 5 00 10 PM" src="https://github.com/Openscapes/website-new/assets/43836046/adfeab67-3d91-41a0-bd57-c58971002d21">

Here, you can control the general appearance/layout of the listing page (e.g. where this listing pulls posts from, how posts are sorted, what information is displayed on the listing page, etc.). Explore the [Quarto documentation](https://quarto.org/docs/websites/website-listings.html) to learn more about listing options.

## Upcoming Events listing

There's also a "mini" listing on the [CONNECT WITH US](https://openscapes.org/connect.html) page, which displays the most recent nine events (across three pages):

<img width="750" alt="Screen Shot 2023-06-28 at 6 12 22 PM" src="https://github.com/Openscapes/website-new/assets/43836046/eed0176d-aa11-4ab2-bfe0-4fd9cdb6994f">

This too will be automatically updated when a new event is added. **Note:** it appears as though events must be written in `.qmd` files for them to appear here (`.rmd` files weren't showing up) -- this may have been user error, but be mindful. Configuration for this mini listing is done in the YAML of [connect.qmd](https://github.com/Openscapes/website-new/blob/326a650a734905c81d286a0739328a5dc7c7f707/connect.qmd#L5C2-L16).

## Adding a new event

1. Create a new subdirectory (folder) inside the `events/` folder and name it using the following convention: `YYYY-MM-DD-short-description` (e.g. `/events/2023-06-28-my-new-event`). This folder name will become the slug of your post's URL (e.g. **https:://openscapes.com/events/2023-06-28-my-new-event/**)

2. Inside your new event folder, add a file named `index.qmd` (it must be named `index.qmd`) -- this is where you'll write your event post (e.g. `/events/2023-06-28-my-new-event/index.qmd`)

3. I recommend adding any images you plan to use in your event post to this same folder (including the preview image that appears on the listing page) so that you can easily call them using relative file paths (e.g. to add the image /events/2023-06-28-my-new-event/other-image.png, to your blog post, the file path would be, `other-image.png`, since it is relative to the `index.qmd` file within the same folder). **Note:** this is not required, but a suggested convention moving forward.

## The [`_metadata.yml`](https://github.com/Openscapes/website-new/blob/main/events/_metadata.yml) file

This file lives inside the `/events` directory (i.e. `/events/_metadata.yml`). Any metadata options specified in this file apply to all event posts within the `/events` directory.

## Event post YAML

Event post-level metadata options are specified in the YAML metadata header of each `index.qmd` file. They all have this general structure (though you're not limited to these YAML options):

```
---
title: "blog post title"
description: "an optional short description" 
author: Author1, Author2, etc.
date: YYYY-MM-DD
categories:
  - community-call # list as many categories as you'd like
  - champions
  - noaa-fisheries
image: image.png # this image should live in the the event post's directory (folder); otherwise, specify a relative file path
---
```

## Draft posts

Adding `draft: true` to the YAML means when the site is built you won’t see it on the listing page but can find it at the direct url!

## Categories

At the time of this website's initial deployment, events are tagged using the following categories (based off [initial discussions with Julie](https://github.com/Openscapes/website-new/issues/9)):

- `champions`
- `community-call`
- `conference`
- `event`
- `mentorship`
- `nasa-framework`
- `noaa-fisheries`
- `talk`
- `workshop`