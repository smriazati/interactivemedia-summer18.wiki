## Goal
Learn about Bootstrap Components

## Lesson: Bootstrap Components

Bootstrap comes with a library of pre-built components like responsive hamburger menus and image carousels (both of these components are *required* to be in Project 2!)

### Responsive navigation 

Responsive navigation collapses into a "hamburger menu" on mobile devices. Read more about this [UI pattern here.](https://en.wikipedia.org/wiki/Hamburger_button)

Learn how to set up responsive navigation by following these tutorials:
* Watch these demonstrations of setting up a collapsible navigation on your site. We pick up the Roy bio site where we left off at the end of the Bootstrap Grid Assignment. You can continue to follow along with your own files, or [download them here.](https://drive.google.com/open?id=1dVtlHm203KtSsuHw_52TCO_ekfAHcI0K)
    * [Responsive Menus Part 1](https://youtu.be/IrhuJwEVG3w)
    * [Responsive Menus Part 2](https://youtu.be/HCasD-BsNp0)
* Read [Bootstrap's documentation on the navbar component here](https://getbootstrap.com/docs/4.0/components/navbar/)
* On Lynda.com, watch the following section of the [Bootstrap 4 Essential Training](https://www.lynda.com/Bootstrap-tutorials/Bootstrap-4-Essential-Training/372545-2.html?org=unc.edu)
    * Using Navs and Navbar Components
* Read [What's the difference between Navs and Navbars](https://stackoverflow.com/questions/14022135/in-twitter-bootstrap-what-is-the-difference-between-the-navbar-and-nav-pills)

### Image Carousels

Learn how to set up a responsive image carousel by following these tutorials:

* Watch [this demonstration of setting up a collapsible navigation on your site](https://youtu.be/MuW2fzoZo3k)
* Read [Bootstrap's documentation on the carousel component here](https://getbootstrap.com/docs/4.0/components/carousel/)
* On Lynda.com, watch the following video of the [Bootstrap 4 Essential Training](https://www.lynda.com/Bootstrap-tutorials/Bootstrap-4-Essential-Training/372545-2.html?org=unc.edu):
   * [Build Carousels - 13 min.](https://www.lynda.com/Bootstrap-tutorials/Build-carousels/372545/702989-4.html?org=unc.edu)

#### On sizing image carousels

Make the image carousel more narrow by placing it inside of a row, inside of column. [Use Bootstrap's offset utilities](https://getbootstrap.com/docs/4.0/layout/grid/#offset-classes) to center it.

    <div class="container">
      <div class="row">
        <div class="col-sm-6 offset-sm-3">
              
          <div id="carousel1" class="carousel slide" data-ride="carousel">
            <div class="carousel-inner">
              <div class="carousel-item active">
                <img class="d-block w-100" src="images/roy1.jpg" alt="funny roy williams">
              </div>
              <div class="carousel-item">
                <img class="d-block w-100" src="images/roy2.jpg" alt="content roy williams">
              </div>
              <div class="carousel-item">
                <img class="d-block w-100" src="images/roy3.jpg" alt="intense roy williams">
              </div>
            </div>
            <a class="carousel-control-prev" href="#carousel1" role="button" data-slide="prev">
              <span class="carousel-control-prev-icon" aria-hidden="true"></span>
              <span class="sr-only">Previous</span>
            </a>
            <a class="carousel-control-next" href="#carousel1" role="button" data-slide="next">
              <span class="carousel-control-next-icon" aria-hidden="true"></span>
              <span class="sr-only">Next</span>
            </a>
          </div>

        </div>
      </div>
    </div>



### An extra component... 

Project 2 asks you to research and integrate _one_ additional component into your site. Check out the [full list of available components here](https://getbootstrap.com/docs/4.0/components/alerts/). Which will you use on your site? Look up relevant tutorials on Lynda.com or YouTube, and share good resources on Piazza for your classmates. 

## Homework

Work on Project 3. Get started with the Bootstrap Starter Template (it's on the Getting Started > Introduction page of the Bootstrap 4 site) to start building your HTML pages for Project 3. 

## Piazza

Don't forget to post a daily Piazza comment for each day of the course. You can discuss the tutorials, post a relevant resource for your peers, share thoughts or questions on Project 3, etc…





