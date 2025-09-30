# SHA-256 Hash Generator

SHA-256 is a cryptographic hash function that produces a fixed 256-bit hash from any input. The process is deterministic (same input always produces the same hash) and irreversible (original data cannot be retrieved from the hash).

In this project, a simple and user-friendly web tool to generate **SHA-256 hash** for **text or files** directly in the browser. This tool does not require any server-side processing and works entirely using JavaScript and the Web Crypto API.


---

## Features

- Generate SHA-256 hash for **text input**.
- Generate SHA-256 hash for **files** (any type, including text, images, or documents).
- **Clean, modern, and responsive interface**.
- No external dependencies; runs entirely in the browser.
- **Mode selection**: choose between text or file input.
- **Instant hash generation** without uploading files to a server.
- Centered inputs and results for a polished user experience.

---

## How It Works

1. **Select a mode**:  
   - Click **Text** to hash plain text.  
   - Click **File** to hash a file.

2. **Provide input**:  
   - If Text mode is selected, enter your text in the textarea.  
   - If File mode is selected, choose a file using the file input.

3. **Generate Hash**:  
   - Click the **Generate Hash** button to compute the SHA-256 hash.  
   - The resulting hash will be displayed below in hexadecimal format.

---

## Technologies Used

- **HTML5**: Structure of the web page.
- **CSS3**: Styling and layout.
- **JavaScript (ES6)**: Logic for mode selection and hash computation.
- **Web Crypto API**: Provides a secure SHA-256 hashing function directly in the browser.

---

## Usage

1. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, etc.).
2. Click **Text** or **File** to select input mode.
3. Enter text or choose a file.
4. Click **Generate Hash**.
5. The SHA-256 hash is displayed below.

---

## Advantages

- **Privacy-focused**: No data leaves your browser.
- **Easy to use**: Intuitive interface for beginners and advanced users.
- **Lightweight**: Pure client-side implementation.

---