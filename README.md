<div align="center">

# Hi ![](https://user-images.githubusercontent.com/18350557/176309783-0785949b-9127-417c-8b55-ab5a4333674e.gif) I'm Khenjan Beronilla

**BS Information Technology**  
📍 Calbayog City, Western Samar, Philippines  
✉️ [khenjanberonilla53@gmail.com](mailto:khenjanberonilla53@gmail.com)

<br />

<a href="https://www.github.com/khenjanberonilla53-spec" target="_blank" rel="noreferrer">
  <img src="https://img.shields.io/github/followers/khenjanberonilla53-spec?logo=github&style=for-the-badge&color=0891b2&labelColor=000000" alt="GitHub Followers" />
</a>

</div>

---

### 🛠️ Tech Stack & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" alt="VS Code" />
</p>

---

### 🌐 Connect With Me

<p align="center">
  <a href="https://www.github.com/khenjanberonilla53-spec" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a

  // Requirement 1: Object literal 1
const obj1 = { a: 1 };
// Requirement 1: Object literal 2
const obj2 = { b: 2 };
// Requirement 1: Object literal 3
const obj3 = { c: 3 };

// Requirement 2: Spread operator on objects
const merged = { ...obj1, ...obj2, ...obj3 };

// Requirement 3: Destructured object 1
const { a } = obj1;
// Requirement 3: Destructured object 2
const { b, c } = merged;

console.log(a, b, c);

// Requirement 1: Class 1
class Item {
  constructor(name) {
    this.name = name;
  }
}

// Requirement 1: Class 2 & Requirement 2: Inheritance
class Book extends Item {
  constructor(name, pages) {
    super(name);
    this.pages = pages;
  }
}

// Requirement 3: Array
const library = [
  new Book("JS Guide", 300),
  new Book("React Essentials", 250)
];

// Requirement 4: Loop
for (let i = 0; i < library.length; i++) {
  console.log(library[i].name, library[i].pages);
}

