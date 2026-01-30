# HTML & CSS Fundamentals

I learned HTML and CSS basics for the first time in this class. It was very interesting to apply them to write this project. I found the emphasis on **organization** particularly interesting. Many tags might have the same practical visual effect, but their denominations are important so that the browser can know "what is what." This is also crucial for accessibility issues.

## 2.1. What is HTML?

**HTML** stands for **H**yper**T**ext **M**arkup **L**anguage. It is a markup language used to **STRUCTURE** the content of the page and give meaning to that content. It is the foundation of any web page.

### The Basic Structure (Boilerplate)

Every HTML file starts with a standard structure that tells the browser how to read the document.

```html
<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gabriela Oliveira | Portfolio</title>
</head>
<body>
   </body>
</html>

```

* **`<!DOCTYPE html>`**: Informs the browser that we are using the most modern version (HTML5).
* **`<html lang="pt">`**: The root element. Defining the language is crucial for accessibility tools (screen readers) and for Google (SEO).
* **`<meta charset="UTF-8">`**: Ensures that accents (á, ç, õ) and emojis appear correctly instead of as strange symbols.
* **`<meta name="viewport" ...>`**: **Essential for responsiveness.** It tells the browser: "Use the actual width of the mobile screen, do not try to shrink the site as if it were a desktop page viewed from afar."

### Semantic HTML

The practice of describing and giving meaning to elements is known as **Semantic HTML**. HTML uses elements to describe the meaning of content (e.g., "this is the main title," "that is a secondary title," "this is a header").

HTML uses **Tags** for this task. Tags communicate the type of content and its **FUNCTION** on the page.

**Why is Semantics important?**
As mentioned earlier, giving meaning to each piece of content helps the browser adapt to the user's needs, specifically **ACCESSIBILITY** needs. It is easier to adapt page content with assistive technologies when those technologies know exactly what each part of the page is. Beyond this crucial function, it keeps the code cleaner and more organized, facilitating maintenance!

*(In another page of this wiki, I will dive deeper into the specific semantic elements and text elements used in this project).*

---

## 2.2. The DOM Structure

If you are a **42 student** or come from a **C** background, think of the DOM as a **Binary Tree**. When the browser loads the HTML, it transforms the code into a tree structure.

**DOM** stands for **D**ocument **O**bject **M**odel:

* **Document**: The entire page.
* **Object**: The HTML tags.
* **Model**: The parent-child-sibling organization.

The DOM is crucial for the web because it is how JavaScript triggers interactivity and transforms a static website into a dynamic one. Each HTML element becomes an object that turns into a node in the tree, and the tree is created based on the Model (the hierarchy).

In my `index.html` and `about.html` files, the tree looks like this:

### Tree: `index.html`

```text
Document
 └── html
      ├── head
      └── body
           ├── header (class="cabecalho")
           │    ├── nav (class="nav-bar")
           │    │    ├── div (class="menu-links")
           │    │    └── div (class="menu-ferramentas")
           │    │
           │    └── div (class="perfil")
           │         ├── img (Foto de Perfil)
           │         └── div (class="texto-perfil")
           │              ├── h1
           │              ├── p
           │              └── div (class="github-stats")
           │
           ├── div (class="layout-dashboard")
           │    ├── aside (class="barra-lateral")
           │    │    ├── div (class="secao-filtros")  <-- Container dos filtros
           │    │    │    ├── div (class="grupo-filtro") -> Label + Select
           │    │    │    └── div (class="grupo-filtro") -> Label + Select
           │    │    │
           │    │    └── div (class="secao-projetos") <-- Container da lista
           │    │         ├── h3
           │    │         └── ul (class="lista-projetos")
           │    │
           │    └── main (class="conteudo-principal")
           │         └── section
           │              ├── h2 (class="titulo-projetos-42")
           │              └── article (class="projeto-42")
           │                   ├── div (class="lado-esquerdo")
           │                   │    ├── img (Banner)
           │                   │    └── a (Botão Repositório)
           │                   │
           │                   └── div (class="lado-direito")
           │                        ├── div (class="info-topo")
           │                        ├── div (class="info-meio")
           │                        │    ├── div (class="explicacao")
           │                        │    └── div (class="conceitos")
           │                        │
           │                        └── div (class="info-baixo") (Tecnologias)
           │
           └── footer (class="rodape")
                ├── div (class="rodape-conteudo")
                │    ├── div (class="rodape-info")
                │    ├── div (class="rodape-menu")
                │    └── div (class="rodape-social")
                │
                └── div (class="rodape-copyright")
```

### Tree: `about.html`

```text
Document
 └── html
      ├── head
      └── body
           ├── header (class="cabecalho")
           │    └── nav (class="nav-bar")
           │         ├── div (Links: Projects, About)
           │         └── div (Tools: Icons, JS Buttons)
           │
           ├── div (class="layout-dashboard")
           │    ├── aside (class="barra-lateral-about")
           │    │    ├── div (Widget: Atualmente)
           │    │    └── div (Widget: Idiomas)
           │    │
           │    └── main (class="conteudo-principal")
           │         └── section (class="about-hero")
           │              ├── h2 (Título Neon: SOBRE MIM)
           │              └── div (class="hero-content")
           │                   ├── div (class="foto-container")
           │                   │    └── img (Foto de Perfil)
           │                   └── div (class="bio-texto")
           │                        ├── p (Intro com destaque)
           │                        ├── p (Parágrafo 2)
           │                        └── p (Parágrafo 3)
           │
           └── footer (class="rodape")
                ├── div (class="rodape-conteudo")
                └── div (class="rodape-copyright")
```

---

## 2.3. What is CSS?

**CSS** stands for **C**ascading **S**tyle **S**heets. It is the language used to style web pages. It is CSS that defines colors, sizes, spacing, and layout.

### The Anatomy of a CSS Rule

To communicate with the browser, CSS uses a structure called a **Rule Set** (or simply a "Rule"). You can think of a Rule as a complete sentence in the CSS language that says: *"Find this element and make it look like this."*

A CSS Rule consists of two main parts: the **Selector** and the **Declaration Block**.

```css
/* Selector       Declaration Block      */
/* ↓                  ↓               */
     .btn-repo {
         background-color: transparent;  /* ← Declaration 1 */
         color: var(--cor-azul-ceu);     /* ← Declaration 2 */
         border: 2px solid blue;         /* ← Declaration 3 */
     }

```

1. **Selector (`.btn-repo`)**: This is the "Who". It selects the HTML element(s) you want to style. It can be a tag (`h1`), a class (`.my-class`), or an ID (`#my-id`).
2. **Declaration Block (`{ ... }`)**: This is the container for your instructions. It starts with an opening curly brace `{` and ends with a closing one `}`.
3. **Declaration**: Inside the block, we have declarations. Each declaration is made of a **Property** and a **Value**, separated by a colon (`:`).
* **Property (`background-color`)**: The "What". Which feature do you want to change? (e.g., color, size, margin).
* **Value (`transparent`)**: The "How". How do you want that feature to look?



**Important:** Each declaration must end with a semicolon (`;`). If you forget it, the browser won't understand where one instruction ends and the next begins, breaking your layout!

---

## 2.4. Conflict Resolution (The "Cascade")

Two important concepts in CSS are **Rules** and **Conflicts**. The "Cascading" in CSS refers to how the browser reads rules and resolves these conflicts when multiple rules target the same element.

### Order of Resolution

The browser follows a hierarchy to decide which style to apply:

1. **Cascade** (Order of appearance)
2. **Specificity** (Weight of the selector)
3. **Inheritance** (Parent to child)

### What is Specificity?

Specificity is a score that the browser assigns to a CSS rule.

* **Tags** (e.g., `h1`) have low specificity.
* **Classes** (e.g., `.my-class`) have medium specificity.
* **IDs** (e.g., `#my-id`) have high specificity.
If two rules target the same element, the one with the higher specificity wins, regardless of order.

### What is Inheritance?

Some CSS properties (like `color` or `font-family`) are passed down from a parent element to its children. If I set the font on the `<body>`, all paragraphs inside will inherit that font unless I specify otherwise.

### Application in this Project

In my project, I utilize the **Cascade** frequently. I declared a standard color palette at the top of the file (using `:root` variables), but depending on the context, I force a different color inside specific rules. The CSS cascading effect respects the most specific or most recent rule to apply these overrides.
