The organization of the repository is straightforward for a Jekyll site, but this document will assume no knowledge of Jekyll. [Here is Jekyll's documentation on the directory structure.](https://jekyllrb.com/docs/structure/)

# Main Content

Much of the actual content for the site exists in the `.html` pages throughout the hierarchy. The current rough hierarchy is something like:

- `/`
  - `index.html` — the home page (accessible at just `/`)
  - `apparel.html` — the hidden page for showing team gear for orders
  - `blog.html` — the main page for the team blog
  - `donate.html` — the redirect to our PayPal donation page
  - `information.html` — the redirect to the current information packet PDF
  - `register.html` — the redirect to the current registration form
  - `store.html` — the redirect to the team swag store
  - `/about/` — information about the team
    - `index.html`
    - `contact.html` — contact information
    - `join.html` — how to join the team
    - `sponsorship.html` — information about how to sponsor the team
  - `/results/` — team depth chart and all-time records
    - `index.html` — the depth chart
    - `records.html` — the team's all-time records
  - `/schedule/` — when and where to find the team
    - `index.html` — the current practice schedule
    - `meets.html` — the season's meet schedule
  - `/team/` — information about the current team
    - `index.html` — the current roster
    - `alumni.html` — a highlights page for past members
    - `marketing.html` — the current marketing board
    - `officers.html` — the current executive board
    - `/team/members/`
      - automatically-generated profile pages for each member on the current roster

You'll notice that many of the pages do not have the data built-in, but rather use a funny non-HTML language (called the Liquid template language) to pull the information from elsewhere. More information below under ["Data"](#data).

# Styling (CSS/SCSS)

*You should not edit any `.css` files!*

All styling is handled through SCSS ("Sassy CSS"). It's better, believe me. You can use variables and stuff to make your life easier.

The main SCSS file is at `/_sass/_base.scss` (SCSS was previously known as "SASS", hence the `_sass` directory. Don't change it. Things will break.)

It's very similar to CSS, except with the addition of variables. You'll find I commented much of the `_base.scss` file, so hopefully it's relatively painless to go through.

The SCSS file is compiled into CSS when Jekyll builds the site. You won't have to do anything special to get it to work.

# Layout Templates

Jekyll provides the ability to create "layout templates". If you look in the `/_layouts/` directory, you'll find templates for the various sections of the site. This is where the sidebar is configured for each section.

Layouts are used by what Jekyll calls ["Front Matter"](https://jekyllrb.com/docs/frontmatter/). For example, if you look at the `/index.html` file, you'll see at the top:

```
---
layout: home
title: Home
permalink: /
---
```

`layout: home` tells Jekyll to look for a file named `/_layouts/home.html`. All of the content of *this* page (`/index.html`) is accessible in the `{{ content }}` variable inside that `/_layouts/home.html` file.

This functionality allows multiple pages to look the same without needing to copy and paste so much code (thank goodness). It essentially just makes your `.html` files composable.

(There's more detailed information on the other directives in the [[Front Matter]] page.)

# Include Templates

Jekyll also provides a mechanism called ["includes"](https://jekyllrb.com/docs/includes/). This allows you to go the other direction — you can include smaller bits of HTMl from one of your main HTML files.

Look inside the `/_layouts/home.html` file. There's a line:

```
        {% include navigation.html %}
```

This tells Jekyll to look in the `/_includes/` directory for a file named `navigation.html` and insert its contents here.

Most includes are just that — they allow you to have smaller pieces of HTML that can be used across the rest of your site, again reducing the amount of copy-and-paste that goes on.



# Data