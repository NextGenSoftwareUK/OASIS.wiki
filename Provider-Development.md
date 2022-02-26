Each provider must contain a main class that inherits from OASISStorageBase and implements the IOASISStorageProvider, IOASISNET interfaces.
The implementation of these interfaces is to write simple CRUD operations for types (models / classes) that are inherited from IAvatar or IHolon, by the data provider (SQL / NoSQL / Some other storage).

Please look at the MongoDBOASIS Provider as a good example of how to implement it for a DB Storage Provider, it can also be adjusted for Blockchain providers, etc such as the SolanaOASIS Provider.