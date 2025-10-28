# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RestFinder.it is a restaurant discovery platform that integrates with Google Places API to provide comprehensive restaurant search and discovery capabilities. The application consists of a Spring Boot backend and React + Vite frontend, supporting bilingual content (IT/EN).

## Technology Stack

**Backend:**
- Spring Boot 3.5.3 (Java 21)
- Spring Data JPA with Hibernate
- Spring Security with form-based authentication
- MySQL database
- Google Places API integration
- Thymeleaf for admin templates

**Frontend:**
- React 19.1.0
- Vite 7.0
- React Router v7
- TailwindCSS 4.1
- i18next for internationalization
- React Google Maps API
- Framer Motion for animations

## Development Commands

### Backend (from `/backend`)
```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run

# Run tests
mvn test

# Skip tests during build
mvn package -DskipTests
```

### Frontend (from `/frontend`)
```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint

# Preview production build
npm run preview
```

### Docker
```bash
# Build and run both services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# Stop services
docker-compose down
```

## Database Configuration

The application expects a MySQL database with the following configuration (see `backend/src/main/resources/application.properties`):

```
Database: rest_finder_db
Host: localhost:3306
Username: root
Password: root
```

Hibernate DDL mode is set to `update`, so schema changes are automatically applied.

## Architecture Overview

### Backend Architecture

**Layered Structure:**
- **Controllers**: Two types exist:
  - `controller/` - Server-side rendered Thymeleaf views for admin back-office
  - `restController/` - REST API endpoints for frontend consumption
- **Services**: Business logic layer (e.g., `RestaurantService`, `GooglePlacesService`, `CategoryService`)
- **Repositories**: Spring Data JPA repositories for database access
- **Models**: JPA entities representing database tables
- **DTOs**: Data transfer objects in `dto/` package for API responses:
  - `card/` - Summary DTOs for list views
  - `details/` - Full detail DTOs for single restaurant views
  - `restaurantGoogle/` - Google Places API response mapping

**Key Domain Models:**
- `Restaurant` - Core entity with N:N relationship to `Category`, 1:N to `ImgRestaurant`
  - Automatically generates URL-friendly slugs from name and placeId
  - Tracks view counts for popularity metrics
  - Uses Google Place ID as unique identifier
- `Category` - Restaurant categorization (cuisine types)
- `User` - Staff users for admin back-office access
- `Faq` - FAQ content management
- `ApiCallStat` - API usage tracking for monitoring

**Google Places Integration:**
- `GooglePlacesService` handles two key operations:
  - Text Search API for discovering multiple restaurants
  - Place Details API for enriching restaurant data
  - Implements pagination with `next_page_token` and required 3.5s delay between pages
- `ImportRestaurantController` provides admin interface for importing restaurants from Google

**Security:**
- Form-based authentication for admin routes (`/admin/**`)
- CSRF disabled for API endpoints
- All API endpoints (`/api/**`) are public
- Only ADMIN role users can access back-office

### Frontend Architecture

**Component Structure:**
- `pages/` - Route-level components (Home, ResultsList, DetailsPage, ContactPage, Faqs)
- `components/` - Reusable UI components (SearchBar, RestaurantCard, NavBar, GoogleMapComponent)
- `layout/` - Layout wrappers (DefaultLayout)
- `context/` - Global state management via React Context

**State Management:**
- `GlobalContext` provides centralized state for:
  - Restaurant search results and pagination
  - Category filtering
  - Price and rating filters
  - Map center coordinates (persisted to localStorage)
  - Single restaurant details
  - Language preference
- Uses React Context API instead of Redux

**Routing:**
- `/` - Home page
- `/ristoranti` - Restaurant search results with filtering
- `/ristorante/:slug` - Individual restaurant details (slug format: `{name}-{placeId}`)
- `/faqs` - FAQ page
- `/assistenza` - Contact/support page

**API Integration:**
- Base API URL: `http://localhost:8080`
- Key endpoints used:
  - `GET /api/restaurants/paged` - Paginated search with filters (HATEOAS format)
  - `GET /api/restaurants/slug/{slug}` - Restaurant details by slug
  - `GET /api/restaurants/most-viewed` - Popular restaurants
  - `GET /api/categories` - All categories for filters

**Internationalization:**
- i18next configured in `i18n.js`
- Translation files in `src/locales/en/` and `src/locales/it/`
- Language preference stored in localStorage

## Important Implementation Details

### Restaurant Search & Filtering
The backend supports comprehensive filtering through `RestaurantService.searchPagedRest()`:
- Text search (searches name, city, address)
- Category filtering
- Minimum rating threshold
- Price category (0-4 scale matching Google Places)
- Results are paginated and return HATEOAS links

### Image Handling
- Primary image stored as filename in `Restaurant.primaryImage`
- Additional images stored in `ImgRestaurant` entity with 1:N relationship
- Uploaded images stored in `./uploaded_images/` directory
- Max file size: 10MB
- Max request size: 50MB
- Image URLs constructed using `app.base-url` property

### Slug Generation
Restaurant slugs are automatically generated and updated when name or placeId changes:
```java
private void updateSlug() {
    if (this.name != null && this.placeId != null) {
        this.slug = (this.name.trim() + "-" + this.placeId.trim())
            .replaceAll("\\s+", "-").toLowerCase();
    }
}
```

### Environment Variables
Frontend requires `.env` file with:
```
VITE_GOOGLE_API=your_google_maps_api_key
```

Backend Google Places API key is in `application.properties`:
```
google.places.api.key=AIzaSyBghfqQ6Sn80boYJbXv1yOWpCH-E2RDOsE
```

## Key Feature Checklist

This project implements features according to `test.md` checklist. Notable completed features:
- Restaurant CRUD operations
- Google Places API integration with text search and place details
- Category management with N:N relationships
- Advanced search with multiple filters
- Paginated results with HATEOAS
- Slug-based URLs for SEO
- View count tracking
- Admin back-office with authentication
- FAQ management
- API usage statistics tracking
- Bilingual support (IT/EN)

## Common Development Scenarios

### Adding a New Restaurant Filter
1. Add query parameter to `RestaurantRestController.pagedList1()`
2. Update `RestaurantService.searchPagedRest()` to accept new parameter
3. Modify the repository specification in the service to apply filter
4. Update frontend `GlobalContext.handleSearch()` to include parameter in API call

### Adding a New API Endpoint
1. Create REST controller method in `restController/` package
2. Add `@CrossOrigin` annotation for CORS support
3. Use `ApiCallStatService.incrementEndpoint()` to track usage
4. Return appropriate DTO from `dto/` package
5. Update frontend context or component to consume new endpoint

### Testing the Application
- Backend runs on `http://localhost:8080`
- Frontend dev server runs on `http://localhost:3000` (or Vite's default port)
- Admin back-office accessible at `http://localhost:8080/admin/restaurants`
- API documentation via manual testing (no Swagger currently configured)
