# Pollinations Chatbox - Karma.yt Experiment

An experimental chat interface powered by Karma.yt, utilizing the advanced AI and image generation capabilities of Pollinations. Explore various AI models for interactive text and image generation, with local storage for seamless conversation continuity. This project is an innovative integration of Pollinations technologies to create a unique and flexible chat experience.

## Recap (2025)

- **Jan 6, 2025**: the whole project landed in two commits: the chat UI (Next.js 14, Tailwind, shadcn/ui), the `/api/messages` route that sends text prompts to `text.pollinations.ai` and builds image URLs on `image.pollinations.ai` (1024×1024, random seed, chosen model), then page metadata.
- Image upload with a vision description is sketched in the API route but commented out.
- Inactive: no commits since January 6, 2025.

## 📦 Stack

- Next.js 14.2 (App Router) · React 18 · TypeScript
- Tailwind CSS 3 · shadcn/ui (Radix)
- Pollinations text and image endpoints; no API key or `.env` needed

## 📧 Contact

If you have any questions or suggestions, feel free to reach out to us via email at: **hello@pollinations.ai**

## 🌍 Social Media

- **Discord**: [Pollinations Discord](https://discord.gg/k9F7SyTgqn)  
- **WhatsApp**: [WhatsApp Group](https://chat.whatsapp.com/JxQEn2FKDny0DdwkDuzoQR)

## 🛠️ Requirements

Before running the project locally, make sure you have the following:

- **Node.js**: Version 16.x or above
- **Next.js**: Used for building and rendering the website.
- **pnpm** (recommended), **npm**, or **bun** for package management.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/chakra-gold/pollinations-chatbox.git
   cd pollinations-chatbox
   ```

2. Install dependencies:

   If using **pnpm** (recommended):

   ```bash
   pnpm install
   ```

   Or using **npm**:

   ```bash
   npm install
   ```

   Or **bun**:

   ```bash
   bun install
   ```

3. Start the development server:

   ```bash
   pnpm dev
   ```

   Or using **npm**:

   ```bash
   npm run dev
   ```

   Or **bun**:

   ```bash
   bun dev
   ```

4. Open the app in your browser at [http://localhost:3000](http://localhost:3000).

Other scripts: `pnpm build`, `pnpm start` and `pnpm lint`.

## 🛠️ Folder Structure

The project follows the standard Next.js conventions with additional folders for organization:

```
/app                # App logic and components, including pages
  /api              # API routes for backend interaction
/components         # Reusable UI components
  /ui               # Custom UI components built with ShadCN and Tailwind
/hooks              # Custom hooks for additional functionality
/lib                # Helper functions and external libraries
/public             # Public assets like images and fonts
/styles             # Global styles, including Tailwind configuration
```

## 🎨 Design and UX

We use **Tailwind CSS** for styling the interface, ensuring a responsive design, while **ShadCN UI** is used for creating a modern and fluid user experience (UX).

## 📚 Full Documentation

For more details on how the Pollinations technology works, visit the official documentation at [Pollinations.ai](https://pollinations.ai).

---

Thank you for exploring the **Pollinations (chatbox) Experiment**! Stay tuned for updates and improvements as we continue the development of this application. If you'd like to contribute or discuss new ideas, join us on **Discord** or the **WhatsApp group**!

[Pollinations Discord](https://discord.gg/k9F7SyTgqn)  
[WhatsApp Group](https://chat.whatsapp.com/JxQEn2FKDny0DdwkDuzoQR)