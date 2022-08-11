> To start using the Book Tracker, you must first set up the system. To do this, you need to download and install XAMPP (following this [link](https://www.apachefriends.org/download.html) will redirect you to [*https://www.apachefriends.org/download.html*](https://www.apachefriends.org/download.html)*).*
>
> Once XAMPP is downloaded and installed on your computer, open your file directory, and locate the XAMPP folder. Within this folder, locate a folder named “htdocs”. If you opted for a default location in your installation of XAMPP, it is most likely in this path: ***C:\xampp\htdocs.***
>
> > This is where the contents of the folder named “**BookTrackerWebsite-main**” should be placed. To be exact, the folder directly inside of the unzipped “**BookTrackerWebsite-main**” folder, named “*Book-Tracker*” should be placed directly into the “*htdocs*” folder as shown in Figure 1.
> >
> > ------
> >
> > IMAGE HERE
> >
> > *Figure 1 - Where to place the Book-Tracker Folder*
> >
> > ------
> >
> > 
> >
> > After that step is completed, open the XAMPP application, which should show the control panel. This is where you will start ***Apache*** and ***mySQL*** as show in Figure 2:
> >
> > ------
> >
> > IMAGE HERE
> >
> > *Figure 2 - Starting Apache and mySQL*
> >
> > ------
> >
> > 
> >
> > Now, open your preferred browser. I personally use Google’s Chrome browser. In the address bar, enter the following url: ***localhost/phpMyAdmin***
> >
> > On the website, you will select ***Databases*** which should be located at the top of the page. Once you click ***Databases***, you will see an option to create a database. Please enter the following for the database name, ***BookInventory***.
> >
> > ------
> >
> > IMAGE HERE
> >
> > *Figure 3 - Create a Database named BookInventory*
> >
> > ------
> >
> > 
> >
> > Once you have entered the name, click the ***Create\*** button and you should see the following image:
> >
> > ------
> >
> > IMAGE HERE
> >
> > *Figure 4 - Database Created*
> >
> > ------
>
> After the database is created, click the database name, and import the provided SQL statement. Once the import is done, double check to make sure the following four tables have been produced: The **Authors** table, the **Books** table, the **Orders** table, and the **Publishers** table.
>
> The system is now set up and ready to use!