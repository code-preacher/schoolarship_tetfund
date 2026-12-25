# TETFund Scholarship Application System

Lets lecturers apply for TETFund scholarships online.

## Features

- Submit an application with a passport photo and admission letter
- Check application status
- Admins manage institutions, departments and applications

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/schoolarship_tetfund.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`.
4. Create a MySQL database named `tetfund` and import `sql/tetfund.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/schoolarship_tetfund/`.

## Database tables

`admin`, `application`, `department`, `school`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `inc/` | Shared includes |
| `library/` | Helper functions |
| `sql/` | Database file |

## Notes

- Uploaded passports and letters are saved in `application_images/` and `application_documents/`. Do not commit real applicants' files.
- Some files still point to a different database name: `inc/config.php` (`transcript`). Update them if you use those pages.
