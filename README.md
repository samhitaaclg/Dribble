# Dribble
Case Study: Dribble Clone
Date:
AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.

DESIGN STEPS:
Step 1:
Clone the repository from GitHub.

Step 2:
Create Django Admin project.

Step 3:
Create a New App under the Django Admin project.

Step 4:
Design a navigation bar with links: Inspiration, Find Work, Learn Design, Go Pro, Sign In, Sign Up.

Step 5:
Add a catchy headline with a search bar.

Step 6:
Use <div> containers for each dribbble shot thumbnail.

Step 7:
Include designer name and likes count below each image.

Step 8:
Include text like “Find your next design inspiration” with a button (“Join Dribbble” or “Explore”).

Step 9:
Create a footer with your name and register number.

Step 10:
Publish the website in the LocalHost.

PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dribbble Clone</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg bg-white shadow-sm">
        <div class="container">

            <a class="navbar-brand fw-bold fs-3 text-danger" href="#">
                dribbble
            </a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarMenu">

                <ul class="navbar-nav me-auto ms-lg-4">
                    <li class="nav-item">
                        <a class="nav-link" href="#">Explore</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#">Find Talent</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#">Inspiration</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#">Learn Design</a>
                    </li>
                </ul>

                <a href="#" class="btn btn-outline-dark me-2">
                    Log in
                </a>

                <a href="#" class="btn btn-danger rounded-pill">
                    Sign up
                </a>

            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="container text-center py-5">

        <span class="badge bg-danger rounded-pill mb-3">
            Discover Creative Work
        </span>

        <h1 class="display-5 fw-bold">
            Discover the world's<br>
            top designers
        </h1>

        <p class="text-secondary mt-3">
            Explore inspiring designs and creative ideas
            from talented designers around the world.
        </p>

        <div class="mt-4">
            <a href="#" class="btn btn-danger rounded-pill px-4">
                Explore Designs
            </a>
        </div>

    </section>

    <!-- Search Section -->
    <section class="container mb-5">

        <div class="row justify-content-center">
            <div class="col-md-8">

                <div class="input-group">
                    <input type="text" class="form-control"
                        placeholder="Search designs...">

                    <button class="btn btn-danger">
                        Search
                    </button>
                </div>

            </div>
        </div>

    </section>

    <!-- Category Section -->
    <section class="container mb-5">

        <div class="d-flex flex-wrap justify-content-center gap-2">

            <button class="btn btn-dark rounded-pill">All</button>
            <button class="btn btn-outline-secondary rounded-pill">Web Design</button>
            <button class="btn btn-outline-secondary rounded-pill">Mobile</button>
            <button class="btn btn-outline-secondary rounded-pill">UI/UX</button>
            <button class="btn btn-outline-secondary rounded-pill">Illustration</button>
            <button class="btn btn-outline-secondary rounded-pill">Branding</button>

        </div>

    </section>

    <!-- Design Cards -->
    <section class="container pb-5">

        <h2 class="text-center fw-bold mb-4">
            Explore Popular Designs
        </h2>

        <div class="row g-4">

            <!-- Card 1 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f"
                        class="card-img-top" alt="Web design">

                    <div class="card-body">
                        <h5 class="card-title">Website Design</h5>
                        <p class="card-text text-secondary">
                            Modern and creative website layouts.
                        </p>
                    </div>

                </div>
            </div>

            <!-- Card 2 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb"
                        class="card-img-top" alt="Graphic design">

                    <div class="card-body">
                        <h5 class="card-title">Graphic Design</h5>
                        <p class="card-text text-secondary">
                            Beautiful graphics and visual ideas.
                        </p>
                    </div>

                </div>
            </div>

            <!-- Card 3 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d"
                        class="card-img-top" alt="Mobile design">

                    <div class="card-body">
                        <h5 class="card-title">Mobile App Design</h5>
                        <p class="card-text text-secondary">
                            Simple and user-friendly mobile interfaces.
                        </p>
                    </div>

                </div>
            </div>

            <!-- Card 4 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1557683316-973673baf926"
                        class="card-img-top" alt="Colorful design">

                    <div class="card-body">
                        <h5 class="card-title">Creative Illustration</h5>
                        <p class="card-text text-secondary">
                            Unique illustrations and artwork.
                        </p>
                    </div>

                </div>
            </div>

            <!-- Card 5 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1497366754035-f200968a6e72"
                        class="card-img-top" alt="Workspace design">

                    <div class="card-body">
                        <h5 class="card-title">Brand Identity</h5>
                        <p class="card-text text-secondary">
                            Creative branding for modern businesses.
                        </p>
                    </div>

                </div>
            </div>

            <!-- Card 6 -->
            <div class="col-12 col-sm-6 col-lg-4">
                <div class="card border-0 shadow-sm h-100">

                    <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f"
                        class="card-img-top" alt="Digital artwork">

                    <div class="card-body">
                        <h5 class="card-title">Digital Art</h5>
                        <p class="card-text text-secondary">
                            Explore amazing digital creativity.
                        </p>
                    </div>

                </div>
            </div>

        </div>

    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-4">

        <h5 class="fw-bold">Dribbble Clone</h5>

        <p class="mb-1">
            Created by Samhitaa
        </p>

        <p class="text-secondary mb-0">
            Responsive Web Design using Bootstrap
        </p>

    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```
OUTPUT:
<img width="1920" height="1080" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/302ba261-b9ec-43d2-b317-ccb7de9f716a" />
<img width="1920" height="1080" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/c653522b-e9f3-4f8a-9000-3bf5bf2ce30c" />
<img width="1920" height="1080" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/1f7f0556-4d3b-4a29-8e83-30e403134d45" />

RESULT:
The project for responsive web design in creating a clone of dribble.com is completed successfully.
