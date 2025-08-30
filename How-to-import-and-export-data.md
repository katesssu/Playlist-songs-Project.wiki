# Import and Export

## Current Capabilities

### Data Persistence
The application currently uses in-memory storage. This means:
- Data is lost when application closes
- No automatic saving between sessions
- Manual export needed for data preservation

## Export Methods

### Manual Export Workaround
```bash
# Redirect output to file (Unix/macOS)
./gradlew run > playlist_export_$(date +%Y%m%d).txt

# Redirect output to file (Windows)
./gradlew run > playlist_export_%date:~10,4%%date:~4,2%%date:~7,2%.txt
```

## Exporting Specific Data

* View All Songs: Option 2 → redirect to file
* View Playlist Content: Option 6 → redirect to file
* Search Results: Option 7 → redirect to file

## Example Export Command
```bash
# Export song list to file
echo "2" | ./gradlew run --console=plain > songs_export.txt
```

## Import Methods
### Manual Import Workaround
Currently, import requires manual re-entry through the application interface.

### Preparation for Import

* Organize data in structured format:
```text
Song Name,Artist,Duration
Bohemian Rhapsody,Queen,5:55
Sweet Child O' Mine,Guns N' Roses,5:03
```
* Have data ready for manual entry
* Use bulk entry techniques

## Future Import/Export Features
### Planned Enhancements

* CSV import/export functionality
* JSON support for structured data
* Backup/restore system
* Cloud synchronization

### Expected Formats
```csv
# Songs export format
id,title,artist,duration
1,Bohemian Rhapsody,Queen,5:55
2,Sweet Child O' Mine,Guns N' Roses,5:03
```
```json
// Playlist export format
{
  "playlists": [
    {
      "id": 1,
      "name": "Classic Rock",
      "songs": [1, 2, 3]
    }
  ]
}
```

## Data Migration Strategies
### Between Sessions

* Export data before closing application
* Note down playlist structures
* Recreate important playlists first

### Version Upgrades 

* Export all data before upgrading
* Keep backup of export files
* Verify import after upgrade

## Best Practices
### Regular Backups

```bash
# Create backup script
#!/bin/bash
BACKUP_DIR=~/playlist_backups
mkdir -p $BACKUP_DIR
./gradlew run > $BACKUP_DIR/backup_$(date +%Y%m%d_%H%M%S).txt
```

## Troubleshooting
### Common Issues

* Data loss: No recovery possible without exports
* Format issues: Ensure proper data formatting for manual entry
* Large collections: Break into smaller batches for manual recreation

### Recovery Steps

* Check if any export files exist
* Recreate from last known good state
* Rebuild important playlists first

## Alternative Approaches
### Manual Documentation

Keep a text file with:

* Song lists with details
* Playlist structures
* Important associations

### Screenshot Preservation

Take screenshots of:

* Song lists (Option 2)
* Playlist contents (Option 6)
* Important search results











