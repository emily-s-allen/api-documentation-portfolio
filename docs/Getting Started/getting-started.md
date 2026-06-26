---
title: About this Documentation Portfolio
excerpt: >-
  tl;dr welcome to my API documentation portfolio. I've included two samples in
  the API Reference: JSONPlaceholder (simple) and TMDb (complex)
hidden: false
next:
  description: >-
    Please check out my sample API Reference docs! JSONPlaceholder is a
    straightforward example of GET and POST requests, while TMDb is a more
    sophisticated example showcasing more complex responses.
  pages:
    - slug: jsonplaceholder-api-quick-start-guide
      title: JSONPlaceholder API Getting Started Guide
      type: endpoint
    - slug: tmdb-authentication
      title: TMDb Authentication
      type: endpoint
---
**What this Portfolio is**

This portfolio is a showcase of my self-taught API documentation skills. I chose JSONPlaceholder as a simple starting point to focus on documenting GET and POST endpoints clearly. I chose TMDb as a more complex, real-world example, allowing me to document authentication, complex responses, and make editorial decisions. These guides are not official documentation for either platform.

***

**My Process and Editorial Choices**

While a lot of API documentation includes options to try out it right in the docs, I opted to learn and use Postman to make calls. I like knowing how things work, and using Postman allowed me to really practice and internalize the structure and format of making API calls, using both the URL bar and the parameter, header, etc. tab options.

Through my testing and documenting, I tried to keep in mind less experienced users and the questions they might have as they used these endpoints. I think that while a lot of response fields seem self-explanatory, clarity is a welcome approach the help make the documentation more accessible to users at all levels. For example, the TMDb GET movie details endpoint response returns an array of IDs representing genres, so I included a brief note directing the user to the correct endpoint to find the names corresponding to the IDs, if needed.

When using the TMDb GET movie credits endpoint I noticed how long the response was -- almost 8,000 lines. That is an unruly amount of data to include in the example code box, so I scrolled through to make sure I understood the outline of the response, and I copy-pasted much shorter samples from each of the two arrays ('cast' and 'crew') to show a truncated, easier to read sample. Plus, I got the bonus practice of making sure I formatted the response correctly!