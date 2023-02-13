### Player
| Responsibilities | Collaborators |
| - | - |
| Contains unique username | QRcode |
| Contains contact information | PlayerController | 
| Contains QR codes associated with account |  |
| Contains user profile picture |  |

### PlayerController
| Responsibilities | Collaborators |
| - | - |
| Adds/removes QR codes form player account | Player |
| Performs a player search using username | QRCode |
| Adds image and geolocation to the QR | QRController |
| Gets list of scanned QR codes | DBConnector  |
| Gets total scores of a player |  |
| Gets the geolocation of a player as a Pair (longitude, latitude) |  |
| Adds comments to QR codes |  |

### DBConnector
| Responsibilities | Collaborators |
| - | - |
| Connects to remote database | Player |
| Gets player, QR data from the remote database | QRCode |
| Performs add/delete/update operations on the database |  |

### QRCode
| Responsibilities | Collaborators |
| - | - |
| Contains the QR code's hash | Player |
| Contains geolocation stored as a Pair (longitude, latitude) |  |
| Contains an image of the QR code |  |
| Contains a unique human-readable name |  |
| Contains a visual representation | |
| Contains a list of comments |  |

### Comment
| Responsibilities | Collaborators |
| - | - |
| Contains player obj | Player |
| Contains a String comment |  |

### LeaderboardController
| Responsibilities | Collaborators |
| - | - |
| Contains list of top ranking players | DBConnector |
| Contains an estimate of the player's rank | Player |
| Gets estimate of the player's rank | |
| Gets list of top ranking players |  |