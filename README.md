# Private Clinic Management

A web app for running a small private clinic: patient records, medical examinations, prescriptions, medicine stock, staff accounts and revenue reports. It is built with ASP.NET Core MVC and Entity Framework Core and uses a layered (clean) architecture.

The project comes with its full software engineering documents: problem statement, use case model, analysis, design and conclusion (in `docs/`).

## Features

- **Patients**: add, edit, search and view patient records.
- **Medical examinations**: create examination forms with diagnoses (diseases) for each patient.
- **Prescriptions**: write prescriptions from the medicine list, with quantity and usage per drug.
- **Medicines**: manage the medicine catalog and prices.
- **Diseases**: manage the list of diseases used in diagnoses.
- **Staff and roles**: manage staff accounts with roles (doctor, staff, …), log in, log out and change password.
- **Reports**: monthly revenue, and the number of medicines sold over a period.
- Paginated lists and search on the main screens.

## Architecture

```
src/
├── ApplicationCore/   Entities, DTOs, service and repository interfaces, services,
│                      specifications, AutoMapper profile (netstandard2.1)
├── Infrastructure/    EF Core DbContext, entity configurations, repositories,
│                      Unit of Work, specification evaluator, seed data
└── MVCPage/           ASP.NET Core MVC web app: controllers, view models, Razor views
docs/                  Software engineering documents (Vietnamese)
```

- The dependencies point inward: **MVCPage → ApplicationCore ← Infrastructure**.
- It uses the Repository, Unit of Work and Specification patterns.
- Main entities: `BenhNhan` (patient), `PhieuKham` (examination form), `Benh` (disease), `ChiTietBenh`, `DonThuoc` (prescription), `ChiTietDonThuoc`, `Thuoc` (medicine), `NhanVien` (staff), `VaiTro` (role).

## Tech stack

- C#, ASP.NET Core 3.0 MVC, Razor views
- Entity Framework Core with SQLite (SQL Server is also supported)
- AutoMapper
- Bootstrap

## Getting started

Requirements: .NET Core 3.0 SDK.

```bash
git clone https://github.com/nguyenhuuduc458/private-clinic-management.git
cd private-clinic-management/src/MVCPage
dotnet restore
dotnet run
```

The app uses the SQLite database `QuanLyPhongMach.db` (connection string `ConnectDB` in `appsettings.json`), and seed data is loaded at startup. Open the URL printed in the console, then log in with a seeded staff account.

## Documents

| File | Content |
|---|---|
| `docs/1-ThongTinChung.doc` | General information |
| `docs/2-PhatBieuBaiToan.doc` | Problem statement |
| `docs/3-MoHinhUseCase.doc` | Use case model |
| `docs/4-PhanTich.doc` | Analysis |
| `docs/5-ThietKe.doc` | Design |
| `docs/6-KetLuan.doc` | Conclusion |

## Author

Nguyễn Hữu Đức
