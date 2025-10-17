# Captcha Solver Application

This is a simple, single-file responsive web application designed to demonstrate a basic client-side captcha solving interface. It uses Tailwind CSS for styling and vanilla JavaScript for functionality.

## Features

- **Responsive Design**: Adapts to various screen sizes using Tailwind CSS.
- **Dynamic Image Loading**: Loads captcha images from a URL parameter (`?url=...`) or defaults to a local `sample.png` file.
- **Client-Side Validation**: For the default `sample.png` image, it provides a basic validation mechanism against a hardcoded answer.
- **User-Friendly Interface**: Clear input field and submission button.

## How to Use

1.  **Clone or Download**: Save the `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  **Place Image**: Ensure `sample.png` is in the same directory as `index.html`.
3.  **Open in Browser**: Open the `index.html` file directly in your web browser.

### Loading Custom Captcha Images

YouYou can specify an external image URL using the `url` query parameter. For example:

`your-local-path/index.html?url=https://example.com/some-captcha-image.png`

When an external URL is provided, the application will display the image, but the client-side validation logic will not be able to 'solve' it, as dynamic OCR is beyond the scope of this client-side implementation. The validation is only active for the `sample.png` default.

### Solving the Default Captcha

If no `url` parameter is provided, the application will display `sample.png`. The correct answer for this image is `ADCR3`.

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: Utility-first CSS framework for styling.
-   **JavaScript**: For dynamic image loading and form handling.

## Project Structure

-   `index.html`: The main application file, containing all HTML, CSS (via CDN), and JavaScript.
-   `README.md`: This file, providing project information.
-   `LICENSE`: The MIT License for the project.
-   `sample.png`: The default captcha image.
