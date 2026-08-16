# CP-Editor
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CP Editor - AML</title>

<style>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #080d1c;
  color: white;
}

header {
  padding: 18px;
  background: #111936;
  text-align: center;
}

header h1 {
  margin: 0;
}

header p {
  color: #aeb8d0;
}

.editor {
  padding: 15px;
}

.toolbar {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  background: #182348;
}

.toolbar span {
  margin-right: auto;
  font-weight: bold;
}

button {
  border: 0;
  border-radius: 7px;
  padding: 9px 16px;
  cursor: pointer;
}

#runButton {
  background: #00aaff;
  color: white;
}

#clearButton {
  background: #39415c;
  color: white;
}

#amlEditor {
  width: 100%;
  height: 430px;
  resize: vertical;

  padding: 18px;

  border: 0;
  outline: none;

  background: #050811;
  color: #dce7ff;

  font-family: monospace;
  font-size: 14px;
  line-height: 1.6;
}

.preview-title {
  padding: 12px;
  background: #182348;
  font-weight: bold;
}

#previewFrame {
  display: block;

  width: 100%;
  height: 500px;

  border: 0;
  background: white;
}

#status {
  padding: 12px 18px;
  background: #111936;
  color: #00d084;
}

/* ---------------------------------
   AML CONTEXT / COMPILER PREVIEW
---------------------------------- */

.preview-mode {
  min-height: 100vh;
}

</style>
</head>


<body>


<header>

<h1>CP Editor</h1>

<p>
Context Parser • AML Compiler
</p>

</header>


<div class="editor">

<div class="toolbar">

<span>AML Code</span>

<button id="runButton">
▶ Run AML
</button>

<button id="clearButton">
Clear
</button>

</div>


<textarea id="amlEditor"><?AML version="1.0"?>

<creative-mode>

  <page title="Creative Mode">

    <header>

      <brand>
        Creative Mode
      </brand>

      <nav>

        <link href="#home">
          Home
        </link>

        <link href="#core">
          Creative Core
        </link>

        <link href="#create">
          Create
        </link>

      </nav>

    </header>


    <main id="home">

      <section class="hero">

        <title>
          Welcome to Creative Mode
        </title>

        <text>
          Imagine. Create. Build.
        </text>

        <button id="startButton">
          Start Creating
        </button>

      </section>


      <section id="core">

        <card>

          <title>
            Creative Core
          </title>

          <text>
            Your central creative workspace.
          </text>

        </card>


        <card>

          <title>
            AI Create
          </title>

          <text>
            Turn ideas into creative projects.
          </text>

        </card>

      </section>

    </main>


    <footer>

      <text>
        Creative Mode
      </text>

    </footer>

  </page>

</creative-mode></textarea>

</div>


<div class="preview-title">
Live Preview
</div>

<iframe id="previewFrame"></iframe>


<div id="status">
CP Ready
</div>


<script>

/* ==========================================
   CONTEXT PARSER — CP
========================================== */

class ContextParser {

  parse(source) {

    if (!source.trim()) {

      throw new Error(
        "AML source is empty."
      );

    }


    if (
      !source.includes(
        "<creative-mode>"
      )
    ) {

      throw new Error(
        "AML root <creative-mode> not found."
      );

    }


    /*
      AML declaration browser XML parser
      ko confuse kar sakti hai.
      Isliye declaration remove kar rahe hain.
    */

    const cleanSource =
      source.replace(
        /<\?AML[\s\S]*?\?>/i,
        ""
      ).trim();


    const parser =
      new DOMParser();


    const xml =
      parser.parseFromString(
        cleanSource,
        "application/xml"
      );


    const error =
      xml.querySelector("parsererror");


    if (error) {

      throw new Error(
        "AML Syntax Error"
      );

    }


    return {

      type: "AMLDocument",

      version: "1.0",

      root: xml.documentElement,

      source: source

    };

  }

}


/* ==========================================
   AML COMPILER
========================================== */

class AMLCompiler {

  compile(context) {

    const root =
      context.root;


    const page =
      root.querySelector("page");


    if (!page) {

      throw new Error(
        "<page> element not found."
      );

    }


    const title =
      page.getAttribute("title") ||
      "AML Application";


    const content =
      this.compileChildren(page);


    return `

<!DOCTYPE html>

<html>

<head>

<meta charset="UTF-8">

<meta
name="viewport"
content="width=device-width, initial-scale=1.0"
>

<title>
${this.escape(title)}
</title>


<style>

/* AML generated CSS */

* {
  box-sizing: border-box;
}

body {

  margin: 0;

  font-family:
    Arial,
    sans-serif;

  background:
    #0b1020;

  color: white;

}


header {

  padding: 20px 8%;

  background:
    #111936;

  display: flex;

  justify-content:
    space-between;

  align-items:
    center;

  flex-wrap: wrap;

}


.brand {

  font-size: 24px;

  font-weight: bold;

}


nav {

  display: flex;

  gap: 20px;

}


nav a {

  color: white;

  text-decoration: none;

}


main {

  padding: 20px;

}


.hero {

  min-height: 60vh;

  display: flex;

  flex-direction: column;

  justify-content: center;

  align-items: center;

  text-align: center;

}


.hero h1 {

  font-size: 48px;

  margin: 10px;

}


.hero p {

  font-size: 20px;

  color: #c7d0e8;

}


.hero button {

  padding: 14px 28px;

  border: 0;

  border-radius: 10px;

  background:
    #00aaff;

  color: white;

  font-size: 16px;

  cursor: pointer;

}


.hero button:hover {

  transform:
    scale(1.05);

}


#core {

  display: flex;

  justify-content:
    center;

  gap: 25px;

  flex-wrap: wrap;

  padding: 40px;

}


card {

  display: block;

  width: 280px;

  padding: 30px;

  border-radius: 18px;

  background:
    #182348;

}


card title {

  display: block;

  font-size: 22px;

  font-weight: bold;

  margin-bottom: 12px;

}


card text {

  color:
    #c9d2ee;

}


footer {

  padding: 25px;

  text-align: center;

  background:
    #111936;

}

</style>

</head>


<body>

${content}


<script>

/* AML Runtime */

const startButton =
document.getElementById(
  "startButton"
);


if (startButton) {

  startButton.addEventListener(
    "click",
    function() {

      alert(
        "Welcome to Creative Mode!"
      );

    }
  );

}

<\/script>


</body>

</html>

`;

  }


  compileChildren(element) {

    let output = "";


    for (
      const node
      of element.children
    ) {

      output +=
        this.compileElement(node);

    }


    return output;

  }


  compileElement(element) {

    const tag =
      element.tagName
        .toLowerCase();


    switch (tag) {


      case "header":

        return `
<header>
${this.compileChildren(element)}
</header>
`;


      case "brand":

        return `
<div class="brand">
${this.getText(element)}
</div>
`;


      case "nav":

        return `
<nav>
${this.compileChildren(element)}
</nav>
`;


      case "link":

        return `
<a href="${this.escape(
          element.getAttribute(
            "href"
          ) || "#"
        )}">
${this.getText(element)}
</a>
`;


      case "main":

        return `
<main
id="${this.escape(
          element.getAttribute(
            "id"
          ) || ""
        )}">
${this.compileChildren(element)}
</main>
`;


      case "section":

        return `
<section
id="${this.escape(
          element.getAttribute(
            "id"
          ) || ""
        )}"
class="${this.escape(
          element.getAttribute(
            "class"
          ) || ""
        )}">
${this.compileChildren(element)}
</section>
`;


      case "title":

        return `
<h1>
${this.getText(element)}
</h1>
`;


      case "text":

        return `
<p>
${this.getText(element)}
</p>
`;


      case "button":

        return `
<button
id="${this.escape(
          element.getAttribute(
            "id"
          ) || ""
        )}">
${this.getText(element)}
</button>
`;


      case "card":

        return `
<card>
${this.compileChildren(element)}
</card>
`;


      case "footer":

        return `
<footer>
${this.compileChildren(element)}
</footer>
`;


      case "page":

        return `
${this.compileChildren(element)}
`;


      default:

        return `
${this.compileChildren(element)}
`;

    }

  }


  getText(element) {

    return this.escape(
      element.textContent.trim()
    );

  }


  escape(value) {

    return String(value)

      .replace(
        /&/g,
        "&amp;"
      )

      .replace(
        /</g,
        "&lt;"
      )

      .replace(
        />/g,
        "&gt;"
      )

      .replace(
        /"/g,
        "&quot;"
      )

      .replace(
        /'/g,
        "&#039;"
      );

  }

}


/* ==========================================
   CP EDITOR
========================================== */

const editor =
document.getElementById(
  "amlEditor"
);


const runButton =
document.getElementById(
  "runButton"
);


const clearButton =
document.getElementById(
  "clearButton"
);


const preview =
document.getElementById(
  "previewFrame"
);


const status =
document.getElementById(
  "status"
);


const cp =
new ContextParser();


const compiler =
new AMLCompiler();


/* ==========================================
   RUN AML
========================================== */

function runAML() {

  try {

    status.textContent =
      "CP: Parsing AML...";


    const source =
      editor.value;


    const context =
      cp.parse(source);


    status.textContent =
      "Compiler: Generating HTML...";


    const html =
      compiler.compile(
        context
      );


    preview.srcdoc =
      html;


    status.textContent =
      "✓ AML compiled successfully";


  }

  catch (error) {

    console.error(error);


    status.textContent =
      "✕ Error: " +
      error.message;

  }

}


/* ==========================================
   BUTTONS
========================================== */

runButton.addEventListener(
  "click",
  runAML
);


clearButton.addEventListener(
  "click",
  function() {

    editor.value = "";

    preview.srcdoc = "";

    status.textContent =
      "Editor cleared.";

  }
);


/* ==========================================
   CTRL + ENTER
========================================== */

editor.addEventListener(
  "keydown",
  function(event) {

    if (
      event.ctrlKey &&
      event.key === "Enter"
    ) {

      runAML();

    }

  }
);


/* ==========================================
   START
========================================== */

runAML();

</script>

</body>
</html>
