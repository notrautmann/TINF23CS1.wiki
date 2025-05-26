## 🚦🧪 Testing-Richtlinien

### 📌 Rahmenbedingungen

* 🔧 **Framework**: Es wird das Framework [pytest](https://pytest.org/) 🐍 verwendet:

  * 📜 Läuft unter der **MIT-Lizenz** 📄.
  * ⚙️ Besitzt out-of-the-box Integrationen mit Flask 🌶️.

* 📊 **Code Coverage**: Die Tests müssen eine Code-Coverage von mindestens **70%** 📈 erreichen.

  * 🚫 **Ausgenommen** hiervon sind die Test-Dateien selbst 🗂️.
  * ✅ Die Erreichung der Coverage wird ebenfalls mit pytest geprüft 🕵️‍♂️🔍.

### 🗂️ Struktur und Ablage

* 📁 **Test-Dateien** werden im Root-Level-Ordner `tests/` abgelegt 📦:

  * 🗃️ **Unterordner sind erlaubt**, um Tests strukturiert und übersichtlich zu halten 🧹✨.

* 📌 **Namensschema der Test-Dateien** 📝:

  * `test_{name_der_getesteten_datei}.py` 📑
  * ℹ️ Beispiel: `test_user_service.py` 🧑‍💻 für Tests zu `user_service.py`.

* 📌 **Namensschema der Test-Funktionen** 🔖:

  * `test_{getestete_funktion}_{erwartetes_verhalten}` ⚙️
  * ℹ️ Beispiel: `test_login_falsches_passwort()` 🔐🚫.

### 📌 Anforderungen an Tests 📏

* 🔗 Tests sind **unabhängig** voneinander und von externer Infrastruktur 🛠️:

  * 🚧 Es dürfen keine Tests geschrieben werden, die die Ergebnisse anderer Tests voraussetzen ⛓️🚫.
  * 🌐 Keine Abhängigkeit von externen Systemen (z. B. Datenbanken 🗄️, APIs 🌐). Falls nötig, diese mittels Mocks 🎭 oder Fixtures 🧩 simulieren.

* 🔍 Tests decken **möglichst alle relevanten Pfade und Szenarien** der getesteten Funktion ab 🌳🛤️:

  * 👍 Nicht nur „Happy Paths“ 😊, sondern auch ⚠️ Fehlerfälle ❌ und Randbedingungen 🔄 sind zu prüfen.