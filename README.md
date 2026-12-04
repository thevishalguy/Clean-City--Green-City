# Clean City, Green City

A static awareness website that presents the purpose, goals, education, and community impact behind creating cleaner, greener, and more sustainable cities.

This project uses simple HTML and CSS to introduce visitors to environmental responsibility, practical waste-management habits, urban sustainability, and the role that education plays in protecting the environment. It is designed as an educational multi-page website that can be opened directly in a modern web browser.

## Overview

**Clean City, Green City** is a visual, beginner-friendly website focused on the relationship between human behavior and a healthy urban environment. The project explains why cities should be kept clean and demonstrates how pollution prevention, recycling, green spaces, and environmental education can support sustainable urban living.

The website is organized as a small collection of connected pages:

- **Main page** — introduces the Clean City message.
- **Home page** — explains the Clean City, Green City concept.
- **Our Goals** — describes environmental goals and sustainable-development ideas.
- **Education** — highlights environmental learning and community awareness.
- **Contact Us** — provides links to social platforms and navigation back through the site.

The project uses large environmental images, color-based page themes, animated elements, navigation buttons, and repeated footer content. It is suitable for learning basic web development and for demonstrating an informational campaign about sustainability.

## Live Purpose

The central message of the project is simple: a clean city is more than a city without visible litter. Clean surroundings, responsible waste disposal, accessible green spaces, and informed citizens contribute to better public health, improved quality of life, and a healthier natural environment.

The pages encourage visitors to consider:

- Why littering is harmful.
- How cleanliness supports public health.
- Why green spaces and urban plants matter.
- How sustainable development balances communities and nature.
- How education can help people make environmentally responsible decisions.
- How small daily actions can contribute to meaningful community change.

## Features

- Multi-page HTML website
- Connected navigation between sections
- Custom CSS styling for each page
- Environmental and sustainability-themed imagery
- Large, easy-to-read informational content
- Animated Earth graphic on the main page
- Animated marquee headings
- Footer information and navigation links
- Social media links on the contact page
- No server-side setup or database required

## Technology Stack

The repository is primarily built with standard front-end web technologies.

| Technology | Purpose |
| --- | --- |
| HTML | Defines each page, content, navigation, images, and links |
| CSS | Controls layout, colors, buttons, backgrounds, footers, and animation |
| GIF and image assets | Provide environmental visuals and graphic elements |

According to GitHub's language analysis, the repository contains approximately **61.9% HTML** and **38.1% CSS**. JavaScript is not required to run the current version of the project.

## Project Structure

The repository is intentionally flat, with HTML pages, CSS files, and image assets stored in the project root.

| File | Description |
| --- | --- |
| `mani.html` | Main landing page and primary navigation menu |
| `home_page.html` | Overview of the Clean City, Green City concept |
| `our goals.html` | Sustainability vision and development goals |
| `Education.html` | Environmental education and learning content |
| `Contact_us.html` | Contact and social media section |
| `css.css` | Styles for the main landing page |
| `homecss.css` | Styles for the home page |
| `our goals.css` | Styles for the goals page |
| `education.css` | Styles for the education page |
| `contacthtml.css` | Styles for the contact page |

Other `.html`, `.css`, `.jpg`, `.jpeg`, `.png`, and `.gif` files are supporting pages or visual assets used by the website.

## Getting Started

### Prerequisites

You only need:

- A modern web browser such as Chrome, Firefox, Edge, or Safari.
- Optional: A code editor such as Visual Studio Code.
- Optional: The Live Server extension for convenient local development.

No package manager, framework, compilation step, or backend service is needed.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/thevishalguy/Clean-City--Green-City.git
```

Move into the project folder:

```bash
cd Clean-City--Green-City
```

Open the main page:

```bash
mani.html
```

You can also open `mani.html` with your browser or start it through VS Code's Live Server extension. After the page loads, use the on-page buttons to visit the Home, Goals, Education, and Contact sections.

## Navigation Flow

The website follows a straightforward navigation sequence:

```text
mani.html
  ├── home_page.html
  │     └── our goals.html
  │           └── Education.html
  │                 └── Contact_us.html
  └── Our Goals
  └── Education
  └── Contact Us
```

Each section includes controls that allow users to return to the main page or move to a previous or next page. Some navigation filenames contain spaces or capitalization differences, so paths should be preserved exactly when reorganizing or renaming files.

## How the Pages Work

### Main Page

The main page acts as the website's entry point. It displays a clean-city heading, a navigation menu, a rotating Earth graphic, a public-awareness slogan, and a footer. The menu uses JavaScript-free HTML button actions to direct users to other pages.

### Home Page

The home page explains the concept of a Clean City, Green City. It combines several environmental images with a written overview of sustainability, cleanliness, and quality of life. The page uses a separate stylesheet and provides navigation to the main page and goals section.

### Our Goals Page

The goals page discusses sustainable urban development and the environmental qualities that an ideal green city should promote. It includes imagery representing the Earth and sustainable development, followed by descriptive information and sequential navigation controls.

### Education Page

The education page explains that environmental education can happen beyond traditional classrooms. It presents the idea of learning through parks, gardens, recycling activities, community projects, and direct interaction with the environment.

### Contact Page

The contact page introduces general social media destinations and uses external links for Facebook, Instagram, YouTube, and X. It also provides buttons for returning to the main page or moving to the previous section.

## Customization

To personalize the project:

1. Edit the headings and paragraphs directly inside the HTML files.
2. Modify page colors and layouts in the matching CSS file.
3. Replace an image by changing the `src` attribute while keeping the filename and location consistent.
4. Update navigation links in the `onclick="window.location.href='...'"` attributes.
5. Add or remove footer items to keep every section visually consistent.
6. Optimize oversized images before publication to reduce load time.

A few useful improvements for future updates would include a responsive layout, a shared stylesheet, a consistent navigation component, semantic HTML, and accessible alternative text for all images.

## Known Limitations

This is an introductory static project, so it has several areas that could be improved:

- Pages contain repeated layout and footer code.
- Filename capitalization and spaces are inconsistent.
- Some HTML contains inline CSS and deprecated presentation elements such as `<marquee>`.
- The contact links currently lead to the general social media websites rather than dedicated organization profiles.
- Several images are large and may slow loading on mobile connections.
- Some layouts may not adapt well to narrow screens.
- The same rights and policy text is used visually but is not linked to real pages.
- There is no form submission or backend contact system.

These limitations do not prevent the project from functioning as a static demonstration, but they provide clear opportunities for refinement.

## Possible Future Improvements

- Replace `<marquee>` elements with modern CSS animations.
- Convert repeated navigation and footer markup into a shared template.
- Use a consistent lowercase naming convention without spaces.
- Add responsive breakpoints for phones and tablets.
- Improve keyboard navigation and screen-reader support.
- Add `alt` text and descriptive titles to every image.
- Add a working contact form.
- Create dedicated About, Services, and Campaign pages.
- Add a reusable design system for headings, cards, colors, and buttons.
- Optimize and standardize image dimensions.
- Use GitHub Pages for a directly accessible hosted version.
- Add automated HTML and CSS validation.

## Contributing

Contributions are welcome. Useful contributions may include accessibility improvements, cleaner HTML, responsive CSS, reduced image sizes, bug fixes, or additional environmental education content.

To contribute:

1. Fork this repository.
2. Create a descriptive feature branch:

   ```bash
   git checkout -b improve-responsive-layout
   ```

3. Make and test your changes in a browser.
4. Commit the changes with a clear message.
5. Push the branch to your fork.
6. Open a pull request explaining what you changed and why.

Please preserve the project's educational purpose and avoid introducing server dependencies unless they are necessary and clearly documented.

## Testing

There is no automated test suite in the current repository. Perform a manual check after changes:

- Open each HTML page in a browser.
- Verify that every navigation button opens the expected file.
- Check linked CSS stylesheets and image paths.
- Test the layout at desktop and mobile widths.
- Confirm that external social links open correctly.
- Inspect the browser console for missing assets or path errors.
- Validate HTML and CSS using an appropriate browser or editor extension.

## Deployment

Because this project is static, it can be hosted by any static web host. To publish it with **GitHub Pages**:

1. Open the repository settings on GitHub.
2. Find the Pages configuration.
3. Select the `main` branch as the deployment source.
4. Save the settings.
5. Open the generated Pages URL.

Set `mani.html` as the entry page or consider renaming it to `index.html` for a more conventional and immediately accessible home URL.

## License

No license file is currently included in this repository. Until a license is added, the repository should be considered unlicensed. If you plan to reuse or redistribute this project, obtain permission from the repository owner or add an appropriate open-source license with the owner's approval.

## Author

Created and maintained by **[thevishalguy](https://github.com/thevishalguy)**.

## Acknowledgments

Thanks to all contributors and sources that support the idea of cleaner, healthier, and more environmentally responsible cities. The included photographs and visual assets are intended to reinforce the project's environmental message.

---

**Don't pay the price—keep your city nice. Don't litter.**