# UsersCRUD 

Aplikacja webowa typu CRUD do zarządzania użytkownikami, zbudowana w oparciu o:
- Java 11
- Maven
- Jakarta EE (Tomcat 10)
- JSP + JSTL
- MySQL
- DataSource (JNDI)

## Funkcjonalności

Aplikacja umożliwia pełne zarządzanie użytkownikami:

### 📄 Lista użytkowników
**URL:** `/user/list`

- wyświetlenie wszystkich użytkowników
- linki:
    - **Pokaż** – szczegóły użytkownika
    - **Edytuj** – edycja danych
    - **Usuń** – usunięcie użytkownika
- link do formularza dodawania nowego użytkownika

---

### ➕ Dodawanie użytkownika
**URL:** `/user/add`

- formularz dodawania użytkownika
- po zatwierdzeniu przekierowanie do `/user/list`

---

### ✏️ Edycja użytkownika
**URL:** `/user/edit`

- formularz edycji danych użytkownika
- hasło należy podać ponownie
- po zatwierdzeniu przekierowanie do `/user/list`

---

### 🔍 Szczegóły użytkownika
**URL:** `/user/show`

- wyświetlenie szczegółowych danych użytkownika
- po powrocie przekierowanie do `/user/list`

---

### ❌ Usuwanie użytkownika
**URL:** `/user/delete`

- usunięcie użytkownika
- po wykonaniu przekierowanie do `/user/list`

---
