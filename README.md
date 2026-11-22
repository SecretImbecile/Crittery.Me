# crittery.me

This repository contains the source code for the [crittery.me](https://crittery.me/) website.
The website is an [ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/overview?view=aspnetcore-10.0) web application, currently running on .NET 10.

## Features

The website was previously a static HTML site, and was converted to a web application to enable the following functionality:

### Event Calendar

Visitors can see which events I'll be attending from the display on the homepage.
Up to two events are displayed: The next meet and the next convention:

> Attending:
> 29 Nov 🔜 WarringtonFurs
> 5 Feb – 8 Feb 🔜 Scotiacon 2027

#### On Event Days

When viewed on an event day, additional information is shown on the homepage:

> Interests include: 🛹 Skateboarding 📷 Photography 🖥️ 3D modelling + gamedev 🎮 Videogames 🎵 Music

### Photos Page

A gallery containing the highlights of my meet photography can be found on the photos page.
The gallery view of each photo displays the name, description and metadata for the photo, including the EXIF camera settings for the photograph.

> **Camera** Canon EOS 6D Mark II
> **Lens** Canon EF 50mm f/1.8 STM
> **Focal** 50 mm
> **Aperture** f/3.5
> **Exposure** 1/160 s
> **ISO** 1600 s
> **Flash** Yes

### Offline CMS

A basic content management system has been created to edit the website's content.
The CMS contains a basic interface made using standard Bootstrap components.

To avoid the need for managing authentication, the CMS has been designed as a Razor class library that is only referenced to solution when running in debug mode.
When publishing the site in its release profile, the CMS is completely detatched from the compiled web application, and cannot be accessed.

The site content is saved to an SQLite database file named `content.db`, and is transferred to the live site on publish.

## Setup

The following assets have been excluded from the repository:

- Character artwork assets
    - Expected to be found in the `/Crittery.Me/wwwroot/img/art` directory
- Photo assets
    - Expected to be found in the `/Crittery.Me/wwwroot/img/photos` directory
- Third-part libraries, tracked by the `libman.json` files
    - Bootstrap Reboot 5.3.x (live site)
        - `Crittery.Me/wwwroot/lib/bootstrap/css/bootstrap-reboot.min.css`
    - Bootstrap 5.3.x (CMS)
        - `Crittery.Me/wwwroot/lib/bootstrap/css/bootstrap.min.css`
        - `Crittery.Me/wwwroot/lib/bootstrap/js/bootstrap.bundle.min.js`
- The [Shantell Sans](https://shantellsans.com/) font
    - Expected to be found at `/Crittery.Me/wwwroot/font/ShantellSans.woff2`

# License
The _crittery.me_ website is free software: you can redistribute it and/or modify it
under the terms of the GNU General Public License as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version.

The _crittery.me_ source code is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more
details.

You should have [received a copy](LICENSE) of the GNU General Public License
along with the crittery.me source code. If not, see https://www.gnu.org/licenses/.
