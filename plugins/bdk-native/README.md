# BDK Native for Claude

BDK Native turns a web app you already run into signed iOS and Android apps for the App Store and Google Play. It works with web apps built with Lovable, Bolt, Replit, Base44, Bubble, v0, Webflow or any other tool or framework: all it needs is a public web address. This plugin connects Claude to BDK's hosted MCP server and adds a skill that tells Claude how to work with BDK safely. With it, Claude can put your web app on your phone as a preview, create and set up a BDK project, open checkout for a build, request builds and give you the links to your delivered builds. It asks for your approval before anything paid or store-facing.

You still enrol in the Apple and Google developer programmes yourself, enter your keys on the BDK portal, test the apps and submit them from your own store accounts. Store approval is decided by Apple and Google, not by BDK.

## What is in it

- **One connection to BDK's hosted MCP server** (Streamable HTTP). The plugin's connector setting holds its address. You sign in with your BDK account in your browser (OAuth). Claude keeps the sign-in; this plugin holds no keys or tokens.
- **One skill, `bdk-native`:** when to use BDK, the rules Claude follows (approval before purchases and builds, no secrets or sign-in codes in chat, no store-approval promises), the step-by-step journeys and the tool reference.

Nothing runs on your computer: the plugin is one connection setting and text files, with no local servers and no executables.

## What it sends and receives

- **Tool calls** go to BDK's server, run by BDK Native on its own website domain. They carry what you ask for, such as your site address and the settings you approve.
- **Sign-in** uses BDK's account service, a project hosted on Supabase that the BDK server names as its sign-in server, and BDK's consent page on its website.
- **Previews:** when a new preview is made, BDK reads your public launch page and sends its title, description and a short excerpt to an AI model to suggest a name, category and loading screen.
- **Images:** if you give the address of a public image, such as an app icon, BDK retrieves it.
- **Reference pages:** Claude may read BDK's public price page and SDK documentation, which the BDK server names, as information. These pages never change the skill's rules.
- **Payments** happen only on Stripe's hosted page, which you open and pay yourself. Claude never pays and never sees your card.
- **Delivered builds:** when you ask, Claude gets the links to your own builds, as the portal's Your Builds page does.

## Things to ask

- "Put my web app on my phone as an app preview."
- "What would iOS and Android builds of my site cost?"
- "Where is my BDK project and what is the next step?"
- "Request the build for my project."
- "Get my latest Android build."

## Connecting

Connect the BDK Native server that comes with this plugin from your Claude connector settings, and sign in with your BDK account.

BDK Native is also listed in Claude's connector directory. That connector is separate from this plugin and gives the tools without this plugin's skill.

## Privacy, terms and help

The plugin's listing links to BDK's privacy policy, terms, support page and documentation.

License: MIT.
