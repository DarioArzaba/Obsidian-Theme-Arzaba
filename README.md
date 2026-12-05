<img alt="Untitled design" src="https://github.com/user-attachments/assets/467b023f-2f29-459d-87c4-ece538d55766" />

<h1 align="center">Arzaba Theme</h1>

> Vibrant and colorful without being distracting, offering a minimal, sharper and sleeker experience designed for long hours of focused note-taking.

If you enjoy it, you can support it by reporting issues, sending a feature requests or, if you’d like, buying me a coffee. Your support means a lot!

<p align="center">
    <a href='https://www.buymeacoffee.com/darioarzaba' target='_blank'><img height='24' style='border:0px;height:24px;' src='https://img.shields.io/badge/Buy%20Me%20a%20Coffee-orange?logo=buy-me-a-coffee' border='0' alt='Buy Me a Coffee' /></a>
</p>

# 🖼️ Previews

<p align="center">
  <img src="https://github.com/user-attachments/assets/781dcac6-b06f-43aa-8f7e-bd688a0b518a" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Preview 1">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0b8408c-e48f-4162-8b45-44543f64e1e6" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Preview 2">
</p>

# 🎨 Extended Designs

Using the <a href="https://github.com/mgmeyers/obsidian-style-settings">Styles Settings</a> plugin, you can access the following designs:

## Wiki

<p align="center">
  <img src="https://github.com/user-attachments/assets/90e59a63-3ee1-417b-bf10-4c84567f7c7c" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Wiki 1">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5ee28367-f5f2-4183-a604-64ec6880b061" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Wiki 2">
</p>

## Past

<p align="center">
  <img src="https://github.com/user-attachments/assets/86470ade-1243-4730-814c-e339bcf3c431"  
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Past 1">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/092982d0-70a1-4738-aee8-27d7b4bf759f" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Past 2">
</p>

## Black and White



<p align="center">
  <img src="https://github.com/user-attachments/assets/7ab28518-50dd-4d39-89ed-3a112dd23081" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Black and White 2">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8023f59a-dde0-4609-b40d-f7fbb7838f09" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Black and White 1">
</p>

## Retro



<p align="center">
  <img src="https://github.com/user-attachments/assets/497a75f9-8e16-48fb-88a4-3359f1ae54a1" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Retro 2">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e58d82e-bba9-43b5-8c58-ffe9eafec6eb" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Retro 1">
</p>

## Ivy

<p align="center">
  <img src="https://github.com/user-attachments/assets/b7016b89-9ffa-45a8-bb49-e07379cdcf55" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Ivy 1">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7932b825-1e62-4c8a-8b5e-04e2fc426ceb" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Ivy 2">
</p>

## Future

<p align="center">
  <img src="https://github.com/user-attachments/assets/92a38ad9-6f51-490f-9d96-1518a9733336"  
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Future 1">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0ca80bb5-f35b-4882-a98c-3dcb0ab1ff80" 
       style="border-radius:12px; box-shadow:0 4px 12px rgba(0,0,0,0.2);" 
       alt="Future 2">
</p>


# 🧠 Design Approach

I highly recommend checking out the [wiki of this repo](https://github.com/DarioArzaba/Obsidian-Theme-Arzaba/wiki) for a behind-the-scenes look at how and why this was created.

# 🚧 Roadmap

- [ ] Optimize the CSS fonts
- [ ] Optimize for mobile
- [ ] Incorporate certain elements like callouts, checkboxes
- [ ] Incorporate core and community plugins
- [ ] Add cool effects to each design
- [ ] Add more designs
- [ ] Create my own typeface
- [ ] Add easter eggs

# 🛠️ Development

The source lives in `src/` as SCSS partials (one file per design, plus base variables, components and fonts). `theme.css` is the compiled output that Obsidian loads, so edit `src/` and rebuild instead of editing `theme.css` directly.

```bash
npm install      # once
npm run build    # compile src/theme.scss -> theme.css
npm run dev      # rebuild on every save
```

# 🩵 Credits

I dedicate this theme to my father, after whom it's named (he was also Dario, and recognized as an artist under our last name), whose paintings inspired many of the colors. I also thank Ivy for her patience while I heroically procrastinated through its creation.

And a big thanks to **you**, for reading this and gave the theme a try. ❤️
