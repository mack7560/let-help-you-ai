# Real Estate App Plan

## Features:

1.  **User Authentication**:
    *   User registration (email/password)
    *   User login/logout
    *   (Optional) Role-based access (e.g., buyer, seller, agent)

2.  **Property Listings**:
    *   Display a list of properties.
    *   Each listing should include:
        *   Image(s)
        *   Title/Address
        *   Price
        *   Brief description
        *   Key features (e.g., bedrooms, bathrooms, area)

3.  **Property Search and Filtering**:
    *   Search bar for location.
    *   Filters for:
        *   Price range
        *   Number of bedrooms/bathrooms
        *   Property type (e.g., apartment, house, land)
        *   (Optional) Amenities

4.  **Property Details Page**:
    *   Detailed view of a single property.
    *   Multiple images (gallery).
    *   Full description.
    *   Detailed features list.
    *   Map integration (optional).
    *   Contact information for the listing agent/owner.

5.  **Database Schema**:
    *   `users` table: id, name, email, password_hash, role, created_at, updated_at
    *   `properties` table: id, user_id (fk to users), title, description, address, city, state, zip_code, price, bedrooms, bathrooms, area, property_type, created_at, updated_at
    *   `property_images` table: id, property_id (fk to properties), image_url, order
    *   `features` table: id, name (e.g., "Swimming Pool", "Gym")
    *   `property_features` table: property_id (fk to properties), feature_id (fk to features)

## Agent Assignments:

*   **Supabase Engineer**:
    *   Set up Supabase project.
    *   Create database schema and tables (`users`, `properties`, `property_images`, `features`, `property_features`).
    *   Implement RLS (Row Level Security) policies.
    *   (Optional) Set up Supabase Auth.
    *   (Optional) Create Edge Functions for custom backend logic if needed.

*   **Frontend Engineer**:
    *   Build the UI components for property listings, search forms, and detail pages.
    *   Implement navigation and routing.
    *   Integrate with Supabase (or backend API) for data fetching and manipulation.
    *   Handle user authentication flow.
    *   Implement image carousels/galleries.
    *   Ensure responsive design.
    *   Utilize provided UI components library.