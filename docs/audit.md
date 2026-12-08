# Audit of baseline (tag baseline-net7)

## Bugs
1. ProducersService.Delete uses _db.Actors instead of Producers.
2. IMoviesService not registered in DI (class is MovieService, interface IMoviesService).
3. Update() in all 4 services: SaveChangesAsync() without await.
4. Create/Edit controller actions are sync and call Update() without await.
5. View("NotFound") used, but no NotFound.cshtml exists.
6. Delete in services: Remove(null) throws ArgumentNullException for missing Id.
7. MoviesController.Details has no null check; Views/Movies has no Details.cshtml.
8. Views/Movies/Index.cshtml links to non-existent Orders/AddItemToShoppingCart and Movies/Edit.
9. MoviesController.Filter uses exact string.Equals and filters in memory instead of SQL.
10. MovieService.GetById has no Include (Cinema, Producer, Actors); Index can NRE on item.Cinema.Name.

## Security
- No [ValidateAntiForgeryToken] on POST actions.
- No UseAuthentication(); Identity not registered; ApplicationUser unused.
- No ViewModels/DTOs; Edit does not check route id == model Id.

## Data and architecture
- EnsureCreated() mixed with EF migrations (use Migrate()).
- Seed runs on every start in every environment; hard-coded CinemaId=3, ProducerId=3.
- Seed images hosted on http://dotnethow.net (external dependency, mixed content).
- Movie: no Required, no EndDate > StartDate check, Producer non-nullable and uninitialized.
- Nullable enabled but applied inconsistently (Actor_Movie.Movie, ApplicationUser.FullName).
- 4 controllers and 4 services are near-copies (DRY); Actor and Producer identical (base class).
- Entities passed directly to views.
- No logging, no global error handler beyond /Home/Error, no tests.

## Repo hygiene and frontend
- Duplicate wwwroot/wwwroot with different site.css (and Bootstrap 4.3.1 vs 5.1.0).
- Bootstrap 5.1.0 outdated; BS4 classes (float-right) used; bundle and min.js both loaded.
- Actors/Create uses <input> for Bio; invalid HTML (<p><h1>).
- Naming: Actor_Movie, Actors_Movies, parameter Id.