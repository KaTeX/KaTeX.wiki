    @Test
    public void testListBooksInHandsOf_0Books(){
        //Given
        LibraryDatabase libraryDatabaseMock = mock(LibraryDatabase.class);
        BookLibrary bookLibrary = new BookLibrary(libraryDatabaseMock);
        LibraryUser user = new LibraryUser("a","a", "555");
        List<Book> resultRentedBooks = new ArrayList<>();
        when(libraryDatabaseMock.listBooksInHandsOf(user)).thenReturn(resultRentedBooks);

        //When
        List <Book> rentedBooks = bookLibrary.listBooksInHandsOf(user);

        //Then
        assertEquals(0, rentedBooks.size());
    }

    @Test
    public void testListBooksInHandsOf_1Books(){
        //Given
        LibraryDatabase libraryDatabaseMock = mock(LibraryDatabase.class);
        BookLibrary bookLibrary = new BookLibrary(libraryDatabaseMock);
        LibraryUser libraryUser = new LibraryUser("a","b","86081900073");
        List<Book> resultRentedBooks = generateListOfNBooks(1);
        when(libraryDatabaseMock.listBooksInHandsOf(libraryUser)).thenReturn(resultRentedBooks);

        //When
        List<Book> rentedBooks = bookLibrary.listBooksInHandsOf(libraryUser);

        //Then
        assertEquals(1, rentedBooks.size());
    }

    @Test
    public void testListBooksInHandsOf_5Books(){
        //Given
        LibraryDatabase libraryDatabaseMock = mock(LibraryDatabase.class);
        BookLibrary bookLibrary = new BookLibrary(libraryDatabaseMock);
        LibraryUser libraryUser = new LibraryUser("a","b","86081900073");
        List<Book> resultRentedBooks = generateListOfNBooks(5);
        when(libraryDatabaseMock.listBooksInHandsOf(libraryUser)).thenReturn(resultRentedBooks);

        //When
        List<Book> rentedBooks = bookLibrary.listBooksInHandsOf(libraryUser);

        //Then
        assertEquals(5, rentedBooks.size());
    }