## Summary

iOS engineer focused on native app and framework architecture. Passionate about crafting complex UX and seamless CI/CD. When I'm not in Xcode, dabble in Node.js and JavaScript.
##

## Portfolio

### Library and bookmarks

Book discovery app built on public catalogue. You get a scrollable wall of covers you can search, narrow by subject and order by publication year, then open any title to see its rating, page count, opening line and edition details. When something catches your eye, one tap adds it to a Bookmarks that lives on your device. There is no account, no checkout and no clutter - just browsing and a place to keep what you found. If a title is available to read or borrow on the Internet Archive, the app links you straight to it.

<img width="1512" height="949" alt="library_and_bookmarks" src="https://github.com/user-attachments/assets/ef8751bc-3d2c-4efd-aca5-5968ab514dcd" />

For readers choosing their next book: browse public catalogue by genre, sort by year and bookmark titles to read later.

For the moment after you finish a book and before you start the next one. Instead of jumping between store pages, bestseller lists and notes to yourself, you scroll one cover-first list of real catalogue records and keep the ones that interest you.

* Every result comes from Open Library, the Internet Archive's public catalogue. You see the cover, the rating, the year and the genre at a glance, and you keep scrolling - more results load as you go.
* Choose from 18 subjects, from Science Fiction and Mystery & Detective to Programming, History and Poetry, then sort by newest or oldest publication year. Search looks at titles and subtitles and ignores capitals and accents.
* Tap the bookmark icon on any book and it is saved to your Bookmarks tab, with its own search and subject filter. Your list stays on your device and works without a connection, so it is there on the train, on a plane, or in a bookshop with bad signal.
* Each book opens to a detail view with author, rating and number of ratings, first publication year, median page count, reader count, the opening sentence, subjects, publishers and ISBNs. If a copy is held by the Internet Archive, a separate sheet links you to it so you can read or borrow it in your browser.
* About your data Shelf has no account system and no analytics or advertising SDKs. Your bookmarks are stored locally on your device and are not uploaded anywhere. To show books, the app sends your search terms, chosen subject and sort order to public API. Cover images are requested from public cover service. Removing the app removes your bookmarks.
* Good to know Book data, ratings and cover images are provided by public API. Read and borrow links open archive.org in your browser, where the Internet Archive's own terms apply.

##

### Sea-surface temperature heatmap

Sea temperature map app for viewing recent hourly sea-surface temperatures across a selected place. The app helps you explore sea-surface conditions by location. Search for a large place such as a sea, gulf, island, beach, or marina, then view a hexagonal heatmap showing recent hourly sea-surface temperatures for that area. The app uses marine data and Apple MapKit search to help you inspect recent sea-surface conditions across a selected region on iPhone or iPad.

<img width="1512" height="949" alt="sea_surface_temperature" src="https://github.com/user-attachments/assets/09c436be-279e-4b0c-838b-8b1b5395fdf0" />

For people exploring coastal areas who want a clear, place-based view of recent sea-surface temperatures. Results are shown as a hexagonal grid with temperature values in cells. Land or unavailable values are displayed differently from water-temperature cells.

**Explore by place:** • Search for a geographic area using the built-in search sheet. • Choose from matching places with an extent of 20 km or more. • Open the search at launch or tap the search button to select a new place.

**See temperatures clearly:** • View sea-surface temperatures on a hexagonal heatmap grid. • Read temperature values in each cell, with land and unavailable values shown separately. • Check the selected place name and current time in the header.

**Move through recent hourly data:** • Use the time slider to inspect available hourly time points. • Play or pause the timeline to animate recent temperature changes. • The app requests recent hourly sea-surface temperature marine data.

**Data and privacy:** • Sea Temperatures does not require an account. • To show results, the app sends search queries to Apple MapKit and geographic coordinates for the selected area to the marine API.

**Compatibility:** • Available for iPhone and iPad. • Requires iOS/iPadOS 16.0 or later.

##

### Photo keyboard for iPhone and iPad

Photo Keyboard is a custom keyboard for iPhone and iPad that puts your photo library one tap away. Instead of leaving a conversation to find a picture and share it, you open the keyboard, tap the photo you want, and paste it into the message, email, or note you are already writing. There is no account and no server: photos are read from your library on the device, copied to the clipboard, and left there for you to paste. It is a simple utility for people who send photos often and want to stay in the flow of writing.

<img width="1512" height="949" alt="photo_keyboard_20261116_1" src="https://github.com/user-attachments/assets/1aba7626-ee0d-47b2-9572-f66b9de84b5d" />

The keyboard reads photos from your library on your device. It does not upload your photos, and the app includes no analytics, advertising, or third-party SDKs. A copied photo is placed on the local clipboard and set to expire after two minutes. It is marked local-only, so it is not sent to your other devices through Universal Clipboard.

• Your photo library in a scrollable grid, newest photos first. • A preview confirmation after each copy, so you can see what is on the clipboard. • The original photo data in its original format, not a compressed screenshot. • A grid that adapts from iPhone to iPad. • No account, no sign-up, and no server. • An interface that follows your system appearance. Photo keyboard for iPhone and iPad.

• Requires iOS or iPadOS 16 or later. • The keyboard needs Full Access and photo library access to work. • Pasting depends on the app you are using; some apps accept images and others do not.

##

### Social media-sharing apps

A set of iOS social apps for sharing photos and moments with friends, groups and followers. They share three core screens: a feed of posts with reactions and comments, a create flow for sharing media and one-to-one and group chat. One app keeps photo quality intact when sending, another places time-limited media.

<img width="2720" height="1840" alt="feed_create_chat_screens" src="https://github.com/user-attachments/assets/af719d53-187f-4271-bf6e-a8e513efbbec" />

Send photos to friends or event groups and see what everyone is posting in your feed:
* Share photos with friends, followers and groups, and react to and comment on posts.
* Chat one-to-one or in groups, with unread badges and the option to edit or delete your messages.
* Create groups with admins and invitations and set group-only or public posts.
* Choose which notifications you get.
* You choose who sees each post: everyone, followers and friends or private.

##

### Street mapping app

Cities change every day and keeping street data fresh takes people on the road. This app is built for drivers and help keep it up to date.

Built core driver-facing screens for a crowdsourced street-mapping app: hourly coverage, driver hours and session details, and an in-app update alert. Developed a data-checking map mode on Apple Maps with custom overlays, showing street segments and how many stops are available, kept smooth for large city areas.

<img width="1279" height="832" alt="street_mapping_app" src="https://github.com/user-attachments/assets/c6a5e321-d03b-47e0-b39e-31c4137740f6" />

• Start a session and drive your assigned streets. • Review every session by date: duration, start time, distance and pay. • Check each session's status: pass, fail or still processing. • Pick any week to see approved earnings and a daily hours history. • Open the hourly coverage view and choose a weekday to see how the day looks hour by hour. • Check street segments on a map to see how many stops are available. • Upload your sessions and pictures from the home screen. • Report a problem from inside the app. • Get a prompt when a new version is available.

* **Interactive Availability Map:** Built high-performance custom overlays on Apple Maps to display real-time stop availability across street segments.
* **Hourly Activity Chart:** Developed a responsive (portrait/landscape) bar chart with a bottom picker sheet and time-of-day iconography (sun, sunset, moon).
* **Earnings & Session Carousel:** Created a 3-page carousel panel featuring summary figures, Blue Streets percentages, session links, and a daily Period History bar chart.
* **Drive History Log:** Implemented a date-grouped drive list tracking duration, start time, distance, and pay, complete with an upload action and color-coded status markers.
* **Custom Update Modal:** Designed an in-app version prompt modal with primary update and dismissal actions.
* **Third-Party Integrations:** Integrated Mixpanel, Branch, Typeform, and push notifications to support analytics, attribution, and user flows.
* **CI/CD Pipeline:** Streamlined builds and releases with Bitrise for faster, repeatable deployments.

##
