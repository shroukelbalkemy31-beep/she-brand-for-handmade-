<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Facebook Post Showcase</title>
    <meta name="description" content="A website featuring a shared Facebook post.">
    <!-- Bootstrap for responsive styling -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { font-family: Arial, sans-serif; }
        .hero { background-color: #f8f9fa; padding: 50px 0; }
        .embed-container { max-width: 600px; margin: 0 auto; }
    </style>
</head>
<body>
    <!-- Header -->
    <nav class="navbar navbar-expand-lg navbar-light bg-white shadow-sm">
        <div class="container">
            <a class="navbar-brand" href="#">Post Showcase</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container text-center">
            <h1>Welcome to the Post Showcase</h1>
            <p class="lead">Check out this amazing Facebook post below!</p>
        </div>
    </section>

    <!-- Main Content: Embedded Post -->
    <section class="py-5">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-md-10 embed-container">
                    <h2 class="text-center mb-4">Featured Post</h2>
                    <!-- Facebook Embed Script -->
                    <div id="fb-root"></div>
                    <script async defer crossorigin="anonymous" src="https://connect.facebook.net/en_US/sdk.js#xfbml=1&version=v18.0"></script>
                    <div class="fb-post" data-href="https://www.facebook.com/share/1atzEMDtcT/" data-width="500" data-show-text="true">
                        <blockquote cite="https://www.facebook.com/share/1atzEMDtcT/" class="fb-xfbml-parse-ignore">
                            <p>Post content will load here. If it doesn't, ensure the post is public.</p>
                            Posted by <a href="https://www.facebook.com/">Facebook</a> on [Date].
                        </blockquote>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Additional Section (e.g., Description) -->
    <section class="bg-light py-5">
        <div class="container text-center">
            <h2>About This Post</h2>
            <p>This website highlights a shared Facebook post. Add your own text, images, or links here to expand it.</p>
            <a href="https://www.facebook.com/share/1atzEMDtcT/" class="btn btn-primary" target="_blank">View Original on Facebook</a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white py-3">
        <div class="container text-center">
            <p>&copy; 2023 Post Showcase. Built with HTML & Bootstrap.</p>
        </div>
    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html># she-brand-for-handmade-
