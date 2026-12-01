# Dribbble Clone

## Case Study: Dribbble Clone

**Date:** 30-11-2026

## Aim
To create a simplified clone of the [Dribbble](https://dribbble.com/) landing page using Django.

## Design Steps

**Step 1:** Clone the repository from GitHub.

**Step 2:** Create a Django Admin project.

**Step 3:** Create a new app under the Django Admin project.

**Step 4:** Design a navigation bar with links: Inspiration, Find Work, Learn Design, Go Pro, Sign In, Sign Up.

**Step 5:** Add a catchy headline with a search bar.

**Step 6:** Use `<div>` containers for each Dribbble shot thumbnail.

**Step 7:** Include the designer name and likes count below each image.

**Step 8:** Include text like "Find your next design inspiration" with a button ("Join Dribbble" or "Explore").

**Step 9:** Create a footer with your name and register number.

**Step 10:** Publish the website on the localhost.

## Program

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dribbble Clone</title>

  <!-- Bootstrap 5 CSS + Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">

  <style>
    body { background: #f3f3f4; font-family: "Helvetica Neue", Arial, sans-serif; }

    /* Navbar */
    .navbar { background: #0d0c22; }
    .navbar-brand { font-family: "Brush Script MT", cursive; font-size: 2rem; color: #ea4c89 !important; }
    .navbar .nav-link { color: #e7e7e9; font-weight: 500; }
    .navbar .nav-link:hover { color: #ea4c89; }
    .btn-signup { background: #ea4c89; color: #fff; border: none; border-radius: 20px; padding: 6px 20px; }
    .btn-signup:hover { background: #d63d78; color: #fff; }

    /* Hero */
    .hero { background: #0d0c22; color: #fff; padding: 70px 0 90px; text-align: center; }
    .hero h1 { font-weight: 800; font-size: 3rem; }
    .hero p { color: #b5b5be; font-size: 1.1rem; }
    .hero .search-box { max-width: 520px; margin: 25px auto 0; }
    .hero .form-control { border-radius: 30px 0 0 30px; padding: 12px 20px; }
    .hero .btn-search { background: #ea4c89; color: #fff; border-radius: 0 30px 30px 0; padding: 12px 25px; }

    /* Shot cards */
    .shot-card { background: #fff; border: none; border-radius: 10px; overflow: hidden; transition: transform .2s, box-shadow .2s; }
    .shot-card:hover { transform: translateY(-5px); box-shadow: 0 10px 25px rgba(0,0,0,.15); }
    .shot-card img { height: 200px; object-fit: cover; }
    .designer { font-weight: 600; color: #0d0c22; font-size: .95rem; }
    .stats { color: #6e6d7a; font-size: .85rem; }

    /* CTA */
    .cta { background: #ffe8f1; text-align: center; padding: 60px 15px; }
    .cta h2 { font-weight: 800; color: #0d0c22; }

    /* Footer */
    footer { background: #0d0c22; color: #b5b5be; text-align: center; padding: 20px 0; }
  </style>
</head>

<body>

  <!-- NAVIGATION BAR -->
  <nav class="navbar navbar-expand-lg navbar-dark sticky-top">
    <div class="container">
      <a class="navbar-brand" href="#">dribbble</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav me-auto">
          <li class="nav-item"><a class="nav-link" href="#">Inspiration</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Find Work</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Learn Design</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Go Pro</a></li>
        </ul>
        <ul class="navbar-nav align-items-lg-center gap-2">
          <li class="nav-item"><a class="nav-link" href="#">Sign In</a></li>
          <li class="nav-item"><a class="btn btn-signup" href="#">Sign Up</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- HERO: HEADLINE + SEARCH BAR -->
  <section class="hero">
    <div class="container">
      <h1>Discover the world's top designers</h1>
      <p>Explore work from the most talented and accomplished designers ready to take on your next project.</p>

      <div class="input-group search-box">
        <input type="text" class="form-control" placeholder="Search for designs, designers...">
        <button class="btn btn-search" type="button"><i class="bi bi-search"></i> Search</button>
      </div>
    </div>
  </section>

  <!-- FILTER BAR -->
  <div class="container my-4">
    <div class="d-flex flex-wrap gap-4 justify-content-center fw-semibold">
      <span>Popular <i class="bi bi-chevron-down"></i></span>
      <span>Shots <i class="bi bi-chevron-down"></i></span>
      <span>Now <i class="bi bi-chevron-down"></i></span>
    </div>
  </div>

  <!-- SHOTS GRID (containers for each dribbble shot thumbnail) -->
  <div class="container pb-5">
    <div class="row g-4">

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot1/500/400" class="card-img-top" alt="Shot 1">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Famous</span>
            <span class="stats"><i class="bi bi-eye"></i> 4,044 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 290</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot2/500/400" class="card-img-top" alt="Shot 2">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Balkan Brothers</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,404 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 236</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot3/500/400" class="card-img-top" alt="Shot 3">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Jan Losert</span>
            <span class="stats"><i class="bi bi-eye"></i> 3,985 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 264</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot4/500/400" class="card-img-top" alt="Shot 4">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Mattias Johansson</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,602 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 186</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot5/500/400" class="card-img-top" alt="Shot 5">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Alfrey Davilla</span>
            <span class="stats"><i class="bi bi-eye"></i> 1,841 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 158</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot6/500/400" class="card-img-top" alt="Shot 6">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Studio-JQ</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,179 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 158</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot7/500/400" class="card-img-top" alt="Shot 7">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Roman Trystram</span>
            <span class="stats"><i class="bi bi-eye"></i> 1,872 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 148</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot8/500/400" class="card-img-top" alt="Shot 8">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">inFullMobile</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,167 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 134</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot9/500/400" class="card-img-top" alt="Shot 9">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">FourPlus Studio</span>
            <span class="stats"><i class="bi bi-eye"></i> 1,371 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 127</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot10/500/400" class="card-img-top" alt="Shot 10">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">MUTI</span>
            <span class="stats"><i class="bi bi-eye"></i> 728 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 118</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot11/500/400" class="card-img-top" alt="Shot 11">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Paperpillar</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,025 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 160</span>
          </div>
        </div>
      </div>

      <div class="col-12 col-sm-6 col-lg-3">
        <div class="card shot-card">
          <img src="https://picsum.photos/seed/shot12/500/400" class="card-img-top" alt="Shot 12">
          <div class="card-body d-flex justify-content-between align-items-center">
            <span class="designer">Ruslan Siiz</span>
            <span class="stats"><i class="bi bi-eye"></i> 2,369 &nbsp; <i class="bi bi-heart-fill text-danger"></i> 178</span>
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- CALL TO ACTION -->
  <section class="cta">
    <h2>Find your next design inspiration</h2>
    <p class="text-muted">Join millions of designers sharing their work every day.</p>
    <a href="#" class="btn btn-signup btn-lg me-2">Join Dribbble</a>
    <a href="#" class="btn btn-outline-dark btn-lg rounded-pill">Explore</a>
  </section>

  <!-- FOOTER -->
  <footer>
    <p class="mb-0">Designed by <strong>SHARMITHA R RAMKUMAR</strong> | Reg. No: <strong>YOUR_REGISTER_NUMBER</strong></p>
  </footer>

  <!-- Bootstrap JS -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Output

<img width="1206" height="832" alt="image" src="https://github.com/user-attachments/assets/c1ee8890-66e7-4675-8d47-5e2e2edbfa42" />
<img width="1160" height="805" alt="image" src="https://github.com/user-attachments/assets/a7a92d58-5752-465d-8549-caecc0e93376" />
<img width="1136" height="803" alt="image" src="https://github.com/user-attachments/assets/e4011e3e-b6f4-43c1-a644-55a55970e663" />
<img width="1158" height="832" alt="image" src="https://github.com/user-attachments/assets/52282eb9-a6bb-452b-80a6-b994ff3d24a0" />


## Result
The project for responsive web design in creating a clone of dribbble.com is completed successfully.
