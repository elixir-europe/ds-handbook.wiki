# Personality
Stamping where we see the page: 
## Personality attributes
* more mass appeal than elite
* middle ground between playful and serious
* middle ground between conventional and rebel
* friendly but an authority
* rather young
<img width="800" alt="image" src="https://github.com/user-attachments/assets/51ae46a2-e498-4b49-88a9-552eaa148e3f" />

## Design attributes
* rather bright than pastel colors
* dark and light colors
* bold and light fonts
* rather monochrome
* rounded corners and edges
* thin lines
* inorganic / structured
<img width="800" alt="image" src="https://github.com/user-attachments/assets/1614e899-58b5-4b06-81fe-52c4da280d59" />
(note that opposites of attributes are not paired)


# Illustration Style
* hand drawn
* clean 
* line drawing with color blobs (sharp edge, organic shape)
* icons
    * Guidance: sign post
    * Case studies / user stories: camp fire
    * Maturity model: mountain with flag on top
    * About: info on standart flag
* main logo
    * logomark: book
    * logo type: in caveat font
* landing page
    * combination of three main icons, connected with road
    * added details (book, talk, more flags / levels)
    * added line fattening for shading effect

# Color Scheme
* modern
* greens with red accent color
    * matches icons story (outdoors)
    * neutral darkest: 0A261C
       * header box
       * h1
       * navigation bar links
    * neutral dark: 5DA684
    * neutral: 8DF2B9
       * h1 backlighting (opacity: ? %)
       * Related pages block
    * accent red: D96248
       * h3
       * related page type indicator?
    * neutral light: D8D6D3
       * navigation bar
    * neutral lightest: EEEEEE
       * body
       * all "white" text
    * black
      * normal text

<img width="241" height="222" alt="image" src="https://github.com/user-attachments/assets/c3631df8-9b8d-4b92-9ac9-b94141a036ca" />


# Fonts
* Inter for headings & body
* Caveat for specific/localized taglines, subtitles, quotes

## Highlights
* "backlight" style: light color half sunken behind the text: 

https://dr-code.ch/fuenf-varianten-um-online-texte-zu-highlighten/

      .color-highlight {
          text-decoration: none;
          box-shadow: inset 0 -.5em 0 rgba(89,177,75,0.75);
          color: inherit;
      }

Use as: `<span class="color-highlight">TEXT</span>`

more versions: https://alvarotrigo.com/blog/css-highlight-text/

      strong {
        position: relative;
      }

      strong::before {
        /* Highlight color */
        background-color: #46b96c;
        content: "";
        position: absolute;
        width: calc(100% + 4px);
        height: 60%;
        left: -2px;
        bottom: 0;
        z-index: -1;
        transform: rotate(-2deg);
      }

# Page look
* angled corners (differeent from RDMkit even with same grid)
    * except page links boxes?
* no "on this site navigation float"

## Grid
* same as RDMkit except bottom container / footer
   * bottom container: spans page, accent background color
       * Relationships / linking to other sections (i.e., G / CS / MM)
   * footer: spans page, tagline
* left navigation bar
* dark header box with section (G, CS, MM, About) navigation buttons