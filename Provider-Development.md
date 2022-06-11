Each provider must contain a main class that inherits from OASISStorageBase and implements the [IOASISStorageProvider](https://github.com/NextGenSoftwareUK/Our-World-OASIS-API-HoloNET-HoloUnity-And-.NET-HDK/blob/master/NextGenSoftware.OASIS.API.Core/Interfaces/Providers/IOASIStorageProvider.cs) & IOASISNET interfaces.
The implementation of these interfaces is to write simple CRUD (Create, Read, Update, Delete) operations for types (models / classes) that are inherited from IAvatar or IHolon, by the data provider (SQL / NoSQL / Blockchain / Some other storage).

Please look at the MongoDBOASIS Provider as a good example of how to implement it for a DB Storage Provider, it can also be adjusted for Blockchain providers, etc such as the SolanaOASIS, EthereumOASIS or EOSOASIS Provider.

For Blockchain providers you need to also implement the IOASISBlockchainStorageProvider, IOASISNFTProvider & IOASISSmartContractProvider interfaces.

For Database providers you need to also implement the IOASISDBStorageProvider interface.