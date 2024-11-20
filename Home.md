Welcome to the mon-site- wiki!
# Create a basic website structure with HTML, CSS, and a placeholder image folder.
import os
from zipfile import ZipFile

# Define the project structure
project_name = "artist_designer_website"
base_path = f"/mnt/data/{project_name}"
os.makedirs(base_path, exist_ok=True)

# File contents
index_html = """<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Votre Nom] - Artiste & Designer</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <div>
            <h1>Bienvenue dans l'univers de [Votre Nom]</h1>
            <p>Artiste et Designer</p>
        </div>
    </header>
    <nav>
        <a href="#about">À propos</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#contact">Contact</a>
    </nav>
    <section id="about">
        <h2>À propos</h2>
        <p>Bienvenue sur mon site ! Je suis [Votre Nom], un artiste et designer passionné par [vos spécialités].</p>
    </section>
    <section id="portfolio">
        <h2>Portfolio</h2>
        <p>Découvrez mes œuvres.</p>
    </section>
    <section id="contact">
        <h2>Contact</h2>
        <form>
            <label for="name">Nom :</label><br>
            <input type="text" id="name" name="name" required><br>
            <label for="email">Email :</label><br>
            <input type="email" id="email" name="email" required><br>
            <label for="message">Message :</label><br>
            <textarea id="message" name="message" rows="5" required></textarea><br>
            <button type="submit">Envoyer</button>
        </form>
    </section>
    <footer>
        <p>&copy; 2024 [Votre Nom]. Tous droits réservés.</p>
    </footer>
</body>
</html>
"""

style_css = """body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f5f5f5;
    color: #333;
}
header {
    background: url('images/background.jpg') no-repeat center center/cover;
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    text-align: center;
}
header h1 {
    font-size: 4em;
    margin: 0;
}
nav {
    background-color: #333;
    color: white;
    padding: 10px 20px;
    display: flex;
    justify-content: space-around;
}
nav a {
    color: white;
    text-decoration: none;
    font-size: 1.2em;
}
section {
    padding: 50px 20px;
    max-width: 1200px;
    margin: auto;
}
footer {
    background-color: #222;
    color: white;
    text-align: center;
    padding: 20px;
}"""

# Create project structure and write files
with open(os.path.join(base_path, "index.html"), "w") as f:
    f.write(index_html)

with open(os.path.join(base_path, "style.css"), "w") as f:
    f.write(style_css)

# Create images folder
os.makedirs(os.path.join(base_path, "images"), exist_ok=True)

# Add placeholder for images
with open(os.path.join(base_path, "images/placeholder.txt"), "w") as f:
    f.write("Place your images here.")

# Compress the folder into a ZIP file
zip_path = f"{base_path}.zip"
with ZipFile(zip_path, 'w') as zipf:
    for root, dirs, files in os.walk(base_path):
        for file in files:
            zipf.write(os.path.join(root, file),
                       os.path.relpath(os.path.join(root, file), base_path))

zip_path
[artist_designer_website 2.zip](https://github.com/user-attachments/files/17830485/artist_designer_website.2.zip)
