## Random Metal Tools Wiki

### 1. Overview

*   **Introduction:** Random Metal Tools is a Streamlit web application designed for discovering and exploring metal music. It provides several tools to find new bands, albums, and releases across a variety of metal subgenres. The application leverages various APIs and web scraping techniques to gather information and present it in an accessible format.
*   **Key Features:**
    *   **Random Metal:** Displays a random metal album from a curated CSV file.
    *   **Random Bandcamp:** Finds a random metal band via Metal-Archives and embeds their Bandcamp player.
    *   **Random New Release:** Scrapes Metalstorm for new metal releases.
    *   **Random by Genres:** Uses the Last.fm API to find random bands within specific metal subgenres.
    *   **Last.fm Manual Scrobbler:** Allows users to log in to Last.fm and manually scrobble albums.
*   **Target Audience:** This application is aimed at metal music enthusiasts, those looking to discover new metal bands, and anyone interested in exploring the vast landscape of metal subgenres.
*   **Link to README:** Refer to the [[README.md](https://www.perplexity.ai/search/link_to_your_readme)](link_to_your_readme) for installation and basic usage instructions.

### 2. Feature Guides

#### 2.1. Random Metal

*   **Description:** The "Random Metal" feature displays a randomly selected album from a local `metal_records.csv` file. This allows users to quickly discover new albums they might not have encountered otherwise.
*   **Usage:**
    1.  Select "Random Metal" from the sidebar.
    2.  Click the "Get Random Metal Album" button.
    3.  The app will display the band name, album title, genre, album cover, and a link to Spotify (if available).
*   **Data Source:** The data is sourced from the `metal_records.csv` file. This CSV contains columns for Band, Album, Genre, Image URL, and Spotify URL.
*   **Customization:** The `metal_records.csv` file can be modified to add more albums or correct existing information.
*   **Limitations:** The results are limited to the data within the `metal_records.csv` file. The Spotify link may not always be available for all albums.
*   **Example Output:**

    ```
    Band: Iron Maiden
    Album: The Number of the Beast
    Genre: Heavy Metal
    [Album cover image displayed]
    [Listen on Spotify link (if available)]
    ```

#### 2.2. Random Bandcamp

*   **Description:** This feature combines Metal-Archives and Bandcamp to discover random metal music. It fetches a random band from Metal-Archives, searches for them on Bandcamp, and embeds the Bandcamp player if the band is identified as metal.
*   **Usage:**
    1.  Select "Random Bandcamp" from the sidebar.
    2.  Click the "Get Random Metal Album from Bandcamp" button.
    3.  The app will display an embedded Bandcamp player with a random metal album.
*   **Process:**
    1.  A random band is fetched from Metal-Archives using the `RANDOM_MA_URL`.
    2.  The band's name is used to search for an album on Bandcamp.
    3.  If a Bandcamp page is found, the app extracts the band name, album name, and tags.
    4.  The tags are checked to ensure the band is metal-related.
    5.  If the band is metal, the Bandcamp player is embedded.
*   **Functions:**
    *   `fetch_band_info(url)`: Fetches band information from Metal-Archives.
    *   `get_bandcamp_album_url(name)`: Searches Bandcamp for a given band and returns the album URL.
    *   `main_bandcamp(url)`: Extracts band name, album name, tags, and iframe code from the Bandcamp page.
    *   `is_metal_band(tags)`: Checks if a band is metal based on its tags.
    *   `get_random_metal_band_iframe()`: Orchestrates the entire process of finding a random metal band and generating the Bandcamp embed code.
*   **Limitations:** This feature depends on the availability and accuracy of information on both Metal-Archives and Bandcamp. It also relies on the Bandcamp page having accurate tags.
*   **Troubleshooting:** If the Bandcamp player doesn't load, it could be due to a network issue or the band not having a Bandcamp page.

#### 2.3. Random New Release

*   **Description:** This feature scrapes the Metalstorm website for recently released metal albums and presents a random selection to the user.
*   **Usage:**
    1.  Select "Random New Release" from the sidebar.
    2.  Click the "Get Random New Release" button.
    3.  The app will display information about a random new release, including the release date, album name, type, genre, album cover (if found on Spotify), and links to Spotify and Bandcamp (if available).
*   **Process:**
    1.  The app scrapes the first three pages of new releases on Metalstorm.
    2.  It extracts the release date, album information, album type, and genre for each release.
    3.  When the user clicks the button, a random album is selected.
    4.  The app searches Spotify and Bandcamp for the selected album to find streaming links and album art.
*   **Functions:**
    *   `scrape_metalstorm(url)`: Scrapes data from a given Metalstorm URL.
    *   `get_spotify_data(album_info)`: Searches Spotify for an album and returns the URL and image URL.
    *   `get_bandcamp_album_url(album_info)`: Searches Bandcamp for an album and returns the URL.
    *   `get_random_album()`: Selects a random album from the scraped data and retrieves Spotify and Bandcamp links.
*   **Limitations:**
    *   The scraping process depends on the structure of the Metalstorm website. Changes to the website could break the scraping functionality.
    *   Only the first three pages of new releases are scraped.
    *   The availability of Spotify and Bandcamp links depends on the accuracy of the album information and the availability of the album on those platforms.
*   **Data Sources:** The feature relies on the Metalstorm website for new release information.
*   **Styling:** Uses custom CSS for the link.

#### 2.4. Random by Genres

*   **Description:** This feature allows users to select a specific metal subgenre and then retrieves a random band and album from Last.fm tagged with that genre. It ensures that returned results have a link to either Spotify or Bandcamp.
*   **Usage:**
    1.  Select "Random by Genres" from the sidebar.
    2.  Choose a metal subgenre from the dropdown menu.
    3.  Click the "Get Random Album" button.
    4.  The app will display the band name, album title, album cover (if available), and links to Spotify and Bandcamp (if available).
*   **Process:**
    1.  The user selects a metal subgenre from a predefined list.
    2.  The app uses the Last.fm API to find a random band tagged with the chosen genre.
    3.  It then retrieves a random album from that band.
    4.  Spotify and Bandcamp are searched for the album.
    5.  Only results with either a Spotify or Bandcamp link are displayed.
*   **Functions:**
    *   `get_random_band_by_genre(genre)`: Finds a random band on Last.fm for a given genre.
    *   `get_random_album_by_band(artist)`: Gets a random album from a band.
    *   `get_spotify_data(artist_name, album_name)`: Searches Spotify for an album.
    *   `get_bandcamp_album_url(artist_name, album_name)`: Searches Bandcamp for an album.
    *   `get_new_album_data()`: Orchestrates the process of finding a band, album, and streaming links.  It includes a loop to ensure a result with at least one streaming link is found.
*   **Limitations:**
    *   The accuracy of the results depends on the tagging system on Last.fm.
    *   Requires valid Last.fm API credentials.
    *   The number of bands/albums returned by Last.fm are limited.
*   **Ensuring Results with Links:** The `get_new_album_data()` function contains a `while True` loop that ensures that the app keeps searching for a band and album until it finds one with either a Spotify or Bandcamp link. This guarantees that the user will always receive a result with at least one streaming link.
*   **Genre Choices:** The available subgenres are: "Heavy Metal", "Thrash Metal", "Death Metal", "Black Metal", "Doom Metal", "Power Metal", "Progressive Metal", "Grindcore", "Folk Metal", "Industrial Metal", "Nu Metal", "Metalcore".

#### 2.5. Last.fm Manual Scrobbler

*   **Description:** This feature allows users to log in to their Last.fm account and manually scrobble albums. It also provides additional functionality, such as displaying artist information, album tracklists, and similar artists.
*   **Usage:**
    1.  Select "Last.fm Manual Scrobbler" from the sidebar.
    2.  Enter your Last.fm username and password to log in.
    3.  Enter the artist name and album name to search for the album.
    4.  Select an action from the dropdown menu: "Scrobble to Last.fm", "Show artist information", "Show album tracklist", or "Show similar artists".
    5.  Click the "Execute" button.
*   **Actions:**
    *   **Scrobble to Last.fm:** Scrobbles all tracks from the selected album to your Last.fm account.
    *   **Show artist information:** Displays the artist's bio summary from Last.fm.
    *   **Show album tracklist:** Displays the tracklist for the selected album.
    *   **Show similar artists:** Displays a list of artists similar to the album's artist.
*   **Functions:**
    *   `initialize_network(username, password)`: Initializes the Last.fm network with the provided credentials.
    *   `search_album(network, artist_name, album_name)`: Searches Last.fm for an album.
    *   `scrobble_album(network, album)`: Scrobbles all tracks from an album to Last.fm.
    *   `show_artist_info(album)`: Retrieves and displays artist information.
    *   `show_tracklist(album)`: Retrieves and displays the album tracklist.
    *   `show_similar_artists(album)`: Retrieves and displays a list of similar artists.
*   **Security:** The password is not stored directly; it is hashed using `pylast.md5` before being sent to Last.fm.
    *   **Disclaimer:** Users should use this feature at their own risk and be cautious about entering their credentials.
*   **Limitations:** Requires a valid Last.fm account and relies on the Last.fm API. The accuracy of the information depends on the Last.fm database.

### 3. API Key Setup

*   **Overview:** The application requires API keys for Spotify and Last.fm to function correctly. These keys should be set as environment variables for security.
*   **Spotify API:**
    1.  Go to the [[Spotify Developer Dashboard](https://developer.spotify.com/)](https://developer.spotify.com/).
    2.  Create a new app and obtain the Client ID and Client Secret.
    3.  Set the `spotify_client_id` and `spotify_client_secret` environment variables with these values.
*   **Last.fm API:**
    1.  Go to the [[Last.fm API page](https://www.last.fm/api)](https://www.last.fm/api).
    2.  Create an API account and obtain the API Key and Secret.
    3.  Set the `API_KEY` and `API_SECRET` environment variables with these values.
*   **Environment Variables:**
    *   Create a `.env` file in the root directory of the project.
    *   Add the following lines to the `.env` file, replacing the placeholders with your actual API keys:

        ```
        spotify_client_id=YOUR_SPOTIFY_CLIENT_ID
        spotify_client_secret=YOUR_SPOTIFY_CLIENT_SECRET
        API_KEY=YOUR_LASTFM_API_KEY
        API_SECRET=YOUR_LASTFM_API_SECRET
        ```

    *   **Note:** Ensure that the `.env` file is added to your `.gitignore` file to prevent your API keys from being committed to the repository.

### 4. Contributing

*   **How to Contribute:** Contributions to Random Metal Tools are welcome! You can contribute by:
    *   Reporting bugs
    *   Suggesting new features
    *   Submitting code changes
*   **Bug Reports:** Please submit bug reports as issues on the GitHub repository.
*   **Feature Requests:** Suggest new features by creating an issue on the GitHub repository.
*   **Code Contributions:**
    1.  Fork the repository.
    2.  Create a new branch for your changes.
    3.  Make your changes and commit them with descriptive commit messages.
    4.  Submit a pull request to the main branch.
*   **Code Style:** Follow the PEP 8 style guidelines for Python code.
*   **Contact:** Contact the project maintainers by creating an issue on the GitHub repository.

### 5. Troubleshooting

*   **App Won't Run:**
    *   Ensure that all dependencies are installed using `pip install -r requirements.txt`.
    *   Verify that the API keys are set up correctly as environment variables.
*   **Last.fm Login Fails:**
    *   Double-check your username and password.
    *   Ensure that the Last.fm API keys are correct.
*   **Bandcamp Embed Doesn't Load:**
    *   Check your internet connection.
    *   Try a different band or album.
    *   Ensure that the Bandcamp website is accessible.
*   **No Results Found (Random by Genres):**
    *   The Last.fm API might be temporarily unavailable.
    *   The selected genre might not have enough tagged bands.
    *   Try a different genre.
*   **Metalstorm Scraping Issues:**
    * The Metalstorm's website structure might have changed. If that occurs, create an issue to fix it.

### 6. License

None