Welcome to the EvoVR documentation - API for integrating virtual tours into web applications.

# Integrate virtual tours into your site or portal in a few easy steps.

## Introduction
Looking for a quick and easy way to integrate virtual tours and immersive virtual reality into your website or blog? Use the EvoVR API provided by WeboBook.

EevoVr is a tool for creating and visualizing virtual tours with immersive virtual reality, it can be integrated into any site or portal with multiple accounts via API.

## API integration
EvoVr consists of two parts, EvoVR Editor and EvoVR Player. The integration of EvoVR Editor and EvoVR Player is done separately.

EvoVR Editor is the tool used to create and edit virtual tours. Integrates in the administrative part of the site, where ads or posts are created or edited.

EvoVR Player is the player that visualizes virtual tours in front of the end user. It must be integrated in the public part of the site, where ads or posts are displayed to end users.

The architecture of EvoVR is built so that it can be integrated into any type of site, both in blogs or corporate sites and in large portals with multiple separate accounts.

## EvoVR Editor integration
There are three steps to add an EvoVR Editor.

Editor integration should be in the admin panel of your site where your ads or posts are created and edited.

* Step 1: Add the CSS link.
* Step 2: Add the JS links, authenticate the application and specify the language.
* Step 3: Add an HTML tag and make the necessary settings.

## Step 1: Add the CSS link
Copy and paste the <code class="highlighter-rouge">&lt;link&gt;</code> styles into the <code class="highlighter-rouge">&lt;head&gt;</code> section of your page.
<figure class="highlight"><pre><code class="language-html" data-lang="html"><span class="nt">&lt;link</span> <span class="na">rel=</span><span class="s">"stylesheet"</span> <span class="na">href=</span><span class="s">"https://webobook.com/css/evovr.css"</span><span class="nt">&gt;</span></code></pre></figure>