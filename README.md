# 🖥 TimeZona – ASP.NET MVC E-Commerce Application

**TimeZona** is an e-commerce web application built with **ASP.NET MVC (.NET Framework)**, **Entity Framework**, and **SQL Server**.

## 📚 Table of Contents
- [About the Project](#about-the-project)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Contact](#contact)
- [License](#license)

---

## About the Project
TimeZona is an e-commerce web application developed with the **ASP.NET MVC (.NET Framework)** pattern. It uses **Entity Framework** for data access and **SQL Server** for database management, with Razor views on the frontend.

- **Developer:** Haluk Can SARIÖZ
- **Framework:** ASP.NET MVC (.NET Framework, C#)
- **ORM:** Entity Framework
- **Database:** SQL Server (LocalDB / Express / SQL Server Management Studio)

---

## Tech Stack
| Layer | Technology |
| --- | --- |
| Backend | C# / ASP.NET MVC (.NET Framework) |
| ORM | Entity Framework |
| Database | SQL Server (`TimeZona.bacpac`) |
| Frontend | Razor views, HTML, CSS, SCSS, JavaScript |
| IDE | Visual Studio |
| Version Control | Git & GitHub |

---

## Getting Started

### Prerequisites
- **Visual Studio** (Windows) with the **"ASP.NET and web development"** workload and .NET Framework targeting pack
- **SQL Server** (Express, Developer, or LocalDB) and **SQL Server Management Studio (SSMS)**
- **Git**

### Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/halukcansarioz/Asp.Net-Mvc.git
   cd Asp.Net-Mvc
   ```

2. **Import the database:**
   - Open **SQL Server Management Studio (SSMS)** and connect to your SQL Server instance.
   - Right-click **Databases** → **Import Data-tier Application...**
   - Select **`TimeZona.bacpac`** from the repository root and follow the wizard to create the database.

3. **Open the solution in Visual Studio:**
   - Open **`TimeZona.sln`** with Visual Studio.

4. **Restore NuGet packages:**
   - In Visual Studio, right-click the solution in Solution Explorer and select **Restore NuGet Packages** (the repository also includes a `packages/` folder).

5. **Configure the connection string:**
   - Verify the connection string in `TimeZona/Web.config` points to your local SQL Server instance and the imported `TimeZona` database.

6. **Run the application:**
   - Press **F5** (or **Ctrl+F5**) in Visual Studio to build and launch the application with IIS Express.

---

## Project Structure
```text
Asp.Net-Mvc/
├── TimeZona/             # ASP.NET MVC (.NET Framework) web application project
├── packages/             # NuGet packages directory
├── TimeZona.sln          # Visual Studio solution file
├── TimeZona.bacpac       # SQL Server database backup (Data-tier Application)
├── .gitattributes        # Git attributes configuration
├── .gitignore            # Git ignore rules
├── LICENSE               # MIT License
└── README.md             # Project documentation
```

---

## Contributing
Contributions, bug fixes, and improvements are always welcome!

1. Fork this repository.
2. Create a branch (`git checkout -b feature/your-feature`).
3. Make your changes and commit (`git commit -m 'docs: describe your change'`).
4. Push your branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

---

## Author & Contact

- **Haluk Can Sarıöz** — System & Test Engineer @ TÜBİTAK BİLGEM
- **Portfolio:** [halukcansarioz.github.io](https://halukcansarioz.github.io/)
- **LinkedIn:** [halukcan-sarıöz](https://www.linkedin.com/in/halukcan-sar%C4%B1%C3%B6z/)
- **GitHub:** [@halukcansarioz](https://github.com/halukcansarioz)
- **X:** [@OzHalukcan](https://x.com/OzHalukcan)
- **Email:** [halukcansarioz19@gmail.com](mailto:halukcansarioz19@gmail.com)

If you find this project helpful, please consider giving it a ⭐!

---

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
