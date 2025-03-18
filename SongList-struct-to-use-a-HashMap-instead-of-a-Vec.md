use near_sdk::collections::UnorderedMap;
use near_sdk::{borsh, BorshDeserialize, BorshSerialize, Deserialize, Serialize, serde};

#[derive(BorshDeserialize, BorshSerialize, Deserialize, Serialize, Debug)]
#[serde(crate = "near_sdk::serde")]
pub struct SongInfo {
    // Define the fields of your SongInfo struct
    pub title: String,
    pub artist: String,
    pub duration: u32, // Example field
    // Add other fields as needed
}

#[derive(BorshDeserialize, BorshSerialize, Debug)]
pub struct SongList {
    songs: UnorderedMap<String, SongInfo>,
}

impl SongList {
    pub fn new() -> Self {
        Self {
            songs: UnorderedMap::new(b"songs_".to_vec()),
        }
    }

    pub fn add_song(&mut self, id: String, song: SongInfo) {
        self.songs.insert(&id, &song);
    }

    pub fn get_song(&self, id: String) -> Option<SongInfo> {
        self.songs.get(&id)
    }

    pub fn remove_song(&mut self, id: String) {
        self.songs.remove(&id);
    }

    pub fn list_songs(&self) -> Vec<(String, SongInfo)> {
        self.songs.to_vec()
    }
}
Explanation:
Imports:
near_sdk::collections::UnorderedMap: This is the HashMap-like data structure provided by the NEAR SDK.
near_sdk::{borsh, BorshDeserialize, BorshSerialize, Deserialize, Serialize, serde}: These are necessary for serialization and deserialization.
SongInfo Struct:
This struct defines the fields of a song. You can add or modify fields as needed.
SongList Struct:
songs: UnorderedMap<String, SongInfo>: This is the HashMap that stores songs, where the key is a unique string identifier (e.g., song ID) and the value is a SongInfo struct.
Methods:
new(): Initializes a new SongList.
add_song(&mut self, id: String, song: SongInfo): Adds a new song to the HashMap.
get_song(&self, id: String) -> Option<SongInfo>: Retrieves a song by its ID.
remove_song(&mut self, id: String): Removes a song by its ID.
list_songs(&self) -> Vec<(String, SongInfo)>: Returns a vector of all song key-value pairs.
Usage Example:
fn main() {
    let mut song_list = SongList::new();

    let song1 = SongInfo {
        title: "Song Title 1".to_string(),
        artist: "Artist 1".to_string(),
        duration: 180,
    };

    let song2 = SongInfo {
        title: "Song Title 2".to_string(),
        artist: "Artist 2".to_string(),
        duration: 240,
    };

    song_list.add_song("1".to_string(), song1);
    song_list.add_song("2".to_string(), song2);

    if let Some(song) = song_list.get_song("1".to_string()) {
        println!("{:?}", song);
    }

    song_list.remove_song("1".to_string());

    for (id, song) in song_list.list_songs() {
        println!("ID: {}, Song: {:?}", id, song);
    }
}
This example demonstrates how to create a SongList, add songs, retrieve a song, remove a song, and list all songs.
Using an UnorderedMap can be more efficient for operations that require frequent lookups, insertions, and deletions, as it provides average O(1) time complexity for these operations.