``// Define the schema for the Ortho-DB database

// Table for storing individual texts
model Text {
  id        Int       @id @default(autoincrement())
  title     String
  content   String
  language  String
  createdAt DateTime @default(now())

  // Relationships
  author    Author?   @relation(fields: [authorId], references: [id])
  authorId  Int?
  category  Category? @relation(fields: [categoryId], references: [id])
  categoryId Int?
}

// Table for storing information about authors of texts
model Author {
  id        Int       @id @default(autoincrement())
  name      String
  bio       String?
  createdAt DateTime @default(now())

  // Relationships
  texts     Text[]
}

// Table for storing information about categories of texts
model Category {
  id        Int       @id @default(autoincrement())
  name      String
  createdAt DateTime @default(now())

  // Relationships
  texts     Text[]
}

// Table for storing translations of texts
model Translation {
  id        Int       @id @default(autoincrement())
  content   String
  language  String
  createdAt DateTime @default(now())

  // Relationships
  text      Text   @relation(fields: [textId], references: [id])
  textId    Int
}

// Table for storing information about books of the Bible
model BibleBook {
  id        Int       @id @default(autoincrement())
  name      String
  testament String // E.g., "Old" or "New"
  createdAt DateTime @default(now())

  // Relationships
  chapters  Chapter[]
}

// Table for storing chapters of Bible books
model Chapter {
  id        Int       @id @default(autoincrement())
  number    Int
  createdAt DateTime @default(now())

  // Relationships
  book      BibleBook @relation(fields: [bookId], references: [id])
  bookId    Int
}

// Table for storing information about Church Fathers and saints
model Saint {
  id        Int       @id @default(autoincrement())
  name      String
  bio       String?
  feastDay  DateTime?
  createdAt DateTime @default(now())

  // Relationships
  texts     Text[]
}

// Table for storing information about liturgical texts
model LiturgicalText {
  id        Int       @id @default(autoincrement())
  title     String
  type      String // E.g., "Prayer", "Creed", "Hymn", "Litany", etc.
  createdAt DateTime @default(now())

  // Relationships
  texts     Text[]
}
``