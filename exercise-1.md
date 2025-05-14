

# Building out a web view in Spring

## Step 1
Your goal is to add a web "view" using Spring Boot to the Blackjack game - because currently it can only be played in the console.  So, you will need to **create a new package called `adapter.in.web` for our web adapter**. This should live in the same package as your other adapter for the console view of the application.  

Remember that we are using hexagonal architecture here - where adapters essentially "adapt" the domain to their respective way of playing the game - whether it's the console or the web view.  This allows for re-use of the domain classes and a much better separation of concerns, along with making it easier to write better tests.

Add a file called BlackjackGameApplication.java - this can be the driving class for Spring boot.  Figure out which annotation to add here.

**_You need to:_** add a bean to this class - try to figure out what should be added as a bean.  Hint: take a look at the Blackjack.java class which drives the console "way" of playing the game, as you build out the "web" way/adapter classes.

Then, inside the web package that you create you will need to create a controller class and a web view as well. For the controller class, name it `BlackjackController`.  This is where you will need to define your @PostMapping (s) and @GetMapping (s).  Add methods for `startGame`, `gameView`, `hitCommand`, `doneView`, `standCommand` - and map all of these to either a postmapping or getmapping.

The controller class constructor should be autowired to the bean that you create in the BlackjackGameApplication.java.  We wont tell you exactly what that bean should be, try to figure it out on your own!

Inside your controller, you will need to update the Model as you go to respond to the 

Note that you can use Thymeleaf for your templating engine to construct a simple view.

## Step 1a - building the view

You will need 3 pages for your view:

1. a static starter page which can be your index.html, which is the entrypoint to playing the game - you can simply add a `start game` button here. 

2. a page to play the game in - call it blackjack.html.  Here you will want to display both the dealer cards and the player's cards.  And, you will want to have **buttons for hit and stand **- and handle those in your controller of course.  

This page will also have to reference the Model, which you will have to update in your controller appropriately.

You can use Thymeleaf or React - it's up to you!  But the examples we have covered thus far in the class should be of great help in doing this.

In this page, you will want to direct to another page to display the final outcome of the game once the game is finished.  That will be the 3rd page.

3. The "done" page - shows the outcome of the game.

Note that you will want to utilize `Model` to reflect the **current** list of dealer cards and player cards.  Remember The reference to the Model in Spring MVC controller methods is automatically managed by Spring’s web framework. By providing this and other similar facilities, Spring enables clean, straightforward interactions between controllers and views, emphasizing separation of concerns and making your code easier to manage and maintain.

What Happens Behind the Scenes
When the Dispatcher Servlet handles a request that comes in to a controller method which declares a Model object as part of it's parameter list:

It checks the method parameters and recognizes the need for a Model object.
Spring then prepares a Model instance and injects it into the method call.
Any attributes added to the Model are then available to the view that renders the response.

Also, remember that Spring MVC is included as part of Spring Web.

Note that you can use Thymeleaf for your templating engine to construct a very simple view.  Remember from the material that we have already covered where Thymeleaf will look for files - in the `resources/templates` folder and also `resources/static` for static html files as well.



Now, you will also need a view helper class that will help you translate from the Game domain class to a view - go ahead and create a class called GameView inside your adapter.in.web folder.  This file will need a static method that will translate a Game object into a view.  You will want something like this - note that you will likely need some helper methods which we have listed here:

```
public class GameView{ 

  private List<String> dealerCards;
  private List<String> playerCards;

  public static GameView of(Game game) {
    //YOU fill in the blanks here
    }
   
  
   private static String displayOf(Card card) {
          //YOU fill in the blanks here
    }

    public List<String> getDealerCards() {
        return dealerCards;
    }


    public List<String> getPlayerCards() {
        return playerCards;
    }




```





