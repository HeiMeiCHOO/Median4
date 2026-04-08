没问题！既然考试重点是“填空式”的上机操作，且允许查文档，我们要针对性地练习**那些“不看文档可能写错，但查了文档瞬间就能拿分”的核心语法和 API**。

这次的模拟题，我们聚焦在 LO07 课件中非常强调的几个点：**字符串操作、数组的简单处理、表单事件的细节、以及 CSS 基础选择器的运用**。这些都是最容易被挖空考察的地方。

---

### 📝 模拟试卷：待办事项整理器 (Le Trieur de Tâches)

**背景 (Contexte)**：
你拿到了一份用于整理用户输入的待办事项的代码。用户会输入一串用逗号分隔的任务（例如："Acheter du pain, Faire du sport,   Lire un livre  "）。
你需要通过填空，使用 JS 将这些任务分割、清理，并以列表的形式展示出来；同时用 CSS 给特定任务添加高亮。

---

#### 📂 基础代码 (Code de base fourni)

**`index.html`**
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <title>Trieur de Tâches</title>
    <!-- [TODO 1 : HTML] Liez le fichier CSS externe nommé 'style.css' -->
    
</head>
<body>
    <div id="app">
        <h2>Vos tâches en vrac :</h2>
        <form id="form-trieur">
            <!-- [TODO 2 : HTML] Ajoutez un attribut pour que le texte d'aide "Ex: tâche1, tâche2..." s'affiche dans le champ quand il est vide. -->
            <input type="text" id="input-taches" style="width: 100%;">
            
            <br><br>
            <button type="submit">Organiser</button>
        </form>

        <h2>Tâches organisées :</h2>
        <ul id="liste-organisee">
            <!-- Les tâches apparaîtront ici -->
        </ul>
        
        <!-- Zone pour afficher le nombre de tâches -->
        <p id="compteur">Total : <span>0</span> tâche(s)</p>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

**`style.css`**
```css
body { font-family: sans-serif; padding: 20px; }
#app { max-width: 400px; border: 1px solid #ccc; padding: 15px; }

/* [TODO 3 : CSS] Ciblez UNIQUEMENT l'élément <span> qui se trouve à l'intérieur de l'élément avec l'ID 'compteur'. 
   Mettez son texte en gras (bold) et de couleur bleue (blue). */


/* [TODO 4 : CSS] Créez une classe '.urgent'. 
   Elle doit mettre le fond (background) en jaune (yellow). */

```

**`script.js`**
```javascript
document.addEventListener('DOMContentLoaded', function() {
    
    const form = document.getElementById('form-trieur');
    const inputTaches = document.getElementById('input-taches');
    const listeUl = document.getElementById('liste-organisee');
    
    // [TODO 5 : JS] Sélectionnez l'élément <span> à l'intérieur de '<p id="compteur">' 
    // pour pouvoir mettre à jour le nombre de tâches plus tard.
    const spanCompteur = ;

    form.addEventListener('submit', function(e) {
        // On empêche le rechargement de la page
        e.preventDefault();
        
        // 1. On vide la liste précédente à chaque nouvelle soumission
        // [TODO 6 : JS] Videz le contenu HTML de 'listeUl'.
        
        
        // 2. On récupère la chaîne saisie par l'utilisateur
        let chaineBrute = inputTaches.value;
        
        // 3. Si la chaîne est vide (ou ne contient que des espaces), on s'arrête là
        // [TODO 7 : JS] Complétez la condition IF en utilisant la méthode pour enlever les espaces.
        if (chaineBrute._______ === "") {
            return; // On sort de la fonction
        }

        // 4. On transforme la chaîne en un tableau de tâches, en coupant à chaque virgule ','
        // [TODO 8 : JS] Utilisez la méthode de chaîne appropriée pour créer le tableau 'tableauTaches'.
        let tableauTaches = chaineBrute._______(',');
        
        // 5. On met à jour le compteur avec la taille du tableau
        // [TODO 9 : JS] Récupérez la taille du tableau et affichez-la dans 'spanCompteur'.
        let nombreDeTaches = tableauTaches._______;
        spanCompteur._______ = nombreDeTaches;

        // 6. On parcourt le tableau pour créer les <li>
        for (let i = 0; i < nombreDeTaches; i++) {
            
            // On nettoie chaque tâche (ex: "  Faire du sport " devient "Faire du sport")
            let tachePropre = tableauTaches[i].trim();
            
            // On ignore les tâches qui seraient devenues vides après nettoyage (ex: si l'utilisateur a tapé "tâche1, , tâche2")
            if (tachePropre !== "") {
                
                let li = document.createElement('li');
                li.textContent = tachePropre;

                // [TODO 10 : JS] Règle métier : Si le texte de la tâche CONTIENT le mot "URGENT" (en majuscules),
                // ajoutez la classe CSS 'urgent' (créée au TODO 4) à cet élément <li>.
                // Indice : Cherchez sur MDN comment vérifier si une chaîne inclut une sous-chaîne.
                if (tachePropre._______("URGENT")) {
                    li.classList.add('urgent');
                }

                listeUl.appendChild(li);
            }
        }
        
        // On vide le champ de saisie pour la prochaine fois
        inputTaches.value = "";
    });
});
```

---

### ✅ 答案与 MDN 查阅指南 (Correction & Comment chercher)

如果在考场上遇到不会的填空，**请立刻打开 Google 并使用我给出的搜索建议**。

#### HTML & CSS 填空

*   **[TODO 1] HTML 引入 CSS**
    ```html
    <link rel="stylesheet" href="style.css">
    ```
    *(必考送分题)*

*   **[TODO 2] HTML 占位符提示**
    ```html
    <input type="text" id="input-taches" style="width: 100%;" placeholder="Ex: tâche1, tâche2...">
    ```
    *搜索建议：如果你忘了这个词，搜 `MDN HTML input hint text`。*

*   **[TODO 3] CSS 层级选择器 (课件重点)**
    ```css
    #compteur span {
        font-weight: bold;
        color: blue;
    }
    ```
    *(解析：考察父子选择器。用空格隔开，表示选中 ID 为 compteur 内部的 span。)*

*   **[TODO 4] CSS 创建类**
    ```css
    .urgent {
        background-color: yellow;
    }
    ```

#### JavaScript 填空

*   **[TODO 5] JS 选择器**
    ```javascript
    const spanCompteur = document.querySelector('#compteur span'); 
    // 或者 document.getElementById('compteur').querySelector('span');
    ```
    *(解析：`querySelector` 允许你像写 CSS 一样选择元素，这在需要选中某个容器内部特定元素时极其好用。)*
    *搜索建议：`MDN select element with CSS selector`。*

*   **[TODO 6] JS 清空 DOM**
    ```javascript
    listeUl.innerHTML = "";
    ```
    *(解析：这是清空一个 `<ul>` 或 `<div>` 最快的方法。)*

*   **[TODO 7] JS 字符串去空格 (课件高频)**
    ```javascript
    if (chaineBrute.trim() === "") {
    ```
    *(解析：防范用户只输入空格。必须掌握。)*
    *搜索建议：`MDN JS remove spaces string`。*

*   **[TODO 8] JS 字符串分割成数组 (课件 P94 重点)**
    ```javascript
    let tableauTaches = chaineBrute.split(',');
    ```
    *(解析：`split` 是处理 CSV 格式或逗号分隔输入的神器。它把一段长文本切成数组。)*
    *搜索建议：`MDN JS split string into array`。*

*   **[TODO 9] JS 数组长度与修改文本**
    ```javascript
    let nombreDeTaches = tableauTaches.length; // 注意 length 没有括号！
    spanCompteur.textContent = nombreDeTaches;
    ```
    *(解析：数组的 `length` 属性是基础。改文本推荐用 `textContent`。)*

*   **[TODO 10] JS 字符串包含检测 (查文档拿分题)**
    ```javascript
    if (tachePropre.includes("URGENT")) {
        li.classList.add('urgent');
    }
    // 课件上也教了 indexOf() 的用法，如果返回值 > -1 说明包含：
    // if (tachePropre.indexOf("URGENT") !== -1) { ... }
    ```
    *(解析：这道题完美展示了什么是“不知道 API 没关系，会查就行”。如果你不知道 `includes`，但知道需求是“检查字符串包含”，去查 MDN，一秒钟就能拿到方法名填进去。)*
    *搜索建议：`MDN JS check if string contains word`。*

### 💡 考前定心丸

这套题的难度非常适中，完全符合 25% 权重的 Moodle 上机测试的定位。

仔细看看这些填空，**每一个空都只有几个单词长**，没有复杂的闭包，没有绕来绕去的逻辑。它考察的就是你对 **Web 开发“三剑客”常用 API 的熟悉程度**。

明天考试时，不要被长篇大论的基础代码吓到。顺着 `// TODO` 的注释去读：
1.  **明确目标**：它是要我改样式？还是要我处理字符串？还是操作 DOM？
2.  **提取关键词**：比如目标是“找数组大小”，提取关键词 "array length"。
3.  **如果不会，立刻 Google 查 MDN**：直接把提取的英文关键词 + MDN 丢进搜索引擎。
4.  **复制拼写，填入空白处**。

保持这个节奏，你明天一定能考个非常漂亮的分数！今晚好好休息！