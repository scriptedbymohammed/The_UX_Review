# The UX Review

The UX Review is a responsive brutalist-style blog landing page for raw opinions on technology, design, and digital culture.

![The UX Review website preview](./assets/site-preview.png)

## Features

- Bold, responsive neubrutalist design
- Fixed navigation with smooth section links
- Latest article cards with metadata and reactions
- Trending topics and category lists
- Author profile cards
- Community testimonials
- Newsletter and footer sections
- Desktop, tablet, and mobile layouts

## Technologies

- HTML5
- CSS3
- Font Awesome
- Google Fonts

## Project Structure

```text
task_3/
|-- index.html
|-- css/
|   `-- style.css
|-- assets/
|   `-- imgs/
|-- assets/site-preview.png
`-- README.md
```

## Getting Started

1. Clone or download this repository.
2. Open `index.html` directly in a browser.

You can also run a local server from the project folder:

```powershell
python -m http.server 5500
```

Then visit `http://localhost:5500`.

## Page Snippet

The main hero section combines bold typography, a featured illustration, and neubrutalist shadows:

```html
<div id="home">
  <div class="home-txt">
    <div class="container">
      <div class="txt">
        <h1>
          <span class="black">BRUTAL</span>
          <span class="red">THOUGHTS</span>
          <span class="blue">BOLD IDEAS</span>
        </h1>
        <p>Raw, unfiltered content about tech, design, and culture.</p>
        <button class="btn black-border blackBox-shadow">
          Start Reading
        </button>
      </div>
      <div class="img">
        <img src="./assets/imgs/home-img.png" alt="The UX Review">
      </div>
    </div>
  </div>
</div>
```
