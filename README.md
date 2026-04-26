# WizytyPrzychodni

ASP.NET Core Web API do obsługi wizyt w przychodni.

Projekt korzysta z:
- ASP.NET Core Web API
- ADO.NET
- Microsoft.Data.SqlClient
- SQL Server

## Endpointy

- GET /api/appointments
- GET /api/appointments/{idAppointment}
- POST /api/appointments
- PUT /api/appointments/{idAppointment}
- DELETE /api/appointments/{idAppointment}

## Baza danych

Baza danych: ClinicAdoNet

Komunikacja z bazą odbywa się ręcznie przez ADO.NET, bez Entity Framework.