<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact - Institutional Website</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <div class="container">
            <div class="container">
                <!-- Insert Logo Image -->
                <img src="images/logo.png" alt="Logo" class="logo">
            <h1>Contact Us</h1>
            <nav>
                <ul>
                    <li><a href="index.html">Home</a></li>
                    <li><a href="about.html">About</a></li>
                    <li class="dropdown">
                        <a href="academics.html">Academics</a>
                        <ul class="dropdown-menu">
                            <li><a href="undergraduate.html">Undergraduate Programs</a></li>
                            <li><a href="postgraduate.html">Postgraduate Programs</a></li>
                            <li><a href="research.html">Research Opportunities</a></li>
                            <li><a href="Dept. of Qur'anic Studies.html">Dept. of Qur'anic Studies</a></li>
                            <li><a href="Dept. Hadith and Related Sciences.html">Dept. Hadith and Related Sciences</a></li>
                            <li><a href="Dept. of Fiqh and Usul al-Fiq.html">Dept. of Fiqh and Usul al-Fiq</a></li>
                            <li><a href="Dept. of Islamic Economics and Finance.html">Dept. of Islamic Economics and Financ</a></li>
                            <li><a href="Dept. of Aqeeda and Philosophy.html">Dept. of Aqeeda and Philosophy</a></li>
                            <li><a href="Dept. of Comparative Religion.html">Dept. of Comparative Religion</a></li>
                            <li><a href="Dept. of Civilizational Studies.html">Dept. of Civilizational Studies</a></li>
                            <li><a href="Dept. of Societal Development.html">Dept. of Societal Development</a></li>
                            <li><a href="Dept. of Arabic Language and Literature.html">Dept. of Arabic Language and Literature</a></li>
                            <li><a href="Dept. of Translation and Comparative Literature.html">Dept. of Translation and Comparative Literature</a></li>
                        </ul>
                        <li class="dropdown">
                            <a href="institute.html">Institutes</a>
                            <ul class="dropdown-menu">
                                <li><a href="dhbengal.in">Darul Huda, West Bengal</a></li>
                                <li><a href="dhassam.in">Darul Huda, Assam</a></li>
                                <li><a href="dhiu.in/hangel-campus">Darul Huda, Hangel Campus</a></li>
                                <li><a href="www.youtube.com/@qisa6696">Quwwatul Islam Arabic College, Mumbai (YouTube)</a></li>
                                <li><a href="dhpc.in">Darul Huda, Punganur, Andhra Pradesh</a></li>
                                <li><a href="dhmc.in">Darul Huda, Maharashtra</a></li>
                                <li><a href="https://www.dhiu.in/affiliated-colleges-.html">Darul Huda, Kasargod</a></li>
                            </ul>
                        </li>
                    <li><a href="admission.html">Admission</a></li>
                    <li><a href="exam.html">Exams</a></li>
                    <li><a href="library.html">Library</a></li>
                    <li><a href="https://portal.dhiu.in/parent">Portal</a></li>
                    <li><a href="contact.html">Contact</a></li>
                    <li class="dropdown">
                        <a href="batchunions.html">Batch Unins</a>
                        <ul class="dropdown-menu">
                            <li><a href="afnan_friends.html">Afnan Friends</a></li>
                            <li><a href="ilfa_brothers.html">Ilfa BROTHERS</a></li>
                            <li><a href="sincere hearts.html">Sincere Hearts</a></li>
                            <li><a href="hikma.html">Hikma Friends</a></li>
                </ul>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <section id="contact-info">
            <div class="container">
                <h2>Get in Touch</h2>
                <p>If you have any questions, feedback, or need assistance, feel free to contact us through the following channels:</p>
                <ul>
                    <li><strong>Email:</strong> info@institution.com</li>
                    <li><strong>Phone:</strong> +123 456 7890</li>
                    <li><strong>Address:</strong> 123 Main Street, City, Country</li>
                </ul>
            </div>
        </section>

        <section id="contact-form">
            <div class="container">
                <h2>Contact Form</h2>
                <p>Alternatively, you can fill out the form below, and we will get back to you as soon as possible.</p>
                <form action="submit_form.php" method="POST">
                    <label for="name">Full Name:</label>
                    <input type="text" id="name" name="name" required>

                    <label for="email">Email Address:</label>
                    <input type="email" id="email" name="email" required>

                    <label for="message">Message:</label>
                    <textarea id="message" name="message" rows="4" required></textarea>

                    <button type="submit">Submit</button>
                </form>
            </div>
        </section>

        <section id="map">
            <div class="container">
                <h2>Our Location</h2>
                <p>Visit us at the following address:</p>
                <div id="google-map">
                    <!-- Insert Google Map Embed Code Here -->
                    <iframe 
    width="600" 
    height="450" 
    frameborder="0" 
    style="border:0;" 
    src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3878.929234236946!2d75.90497381511084!3d11.04942089999998!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3ba64d7953da2179%3A0x64394b3738fa5a74!2sNATIONAL%20INSTITUTE%2C%20DHIU%20CHEMMAD!5e0!3m2!1sen!2sin!4v1605644218963!5m2!1sen!2sin" 
    allowfullscreen="" 
    loading="lazy">
</iframe>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2024 Institutional Name. All rights reserved.</p>
        </div>
    </footer>
</body>
</html>
