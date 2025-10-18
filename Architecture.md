# Project Architecture
Pingie is separated into four dotnet projects:
- `Data`: Is for the data layer containing database context, migrations, models, repositories.
- `Application`: Contains mainly the business layer like the services.
- `Pingie`: The maui project containing the application itself
- `Shared`: Containing the resources shared between all the other projects.

