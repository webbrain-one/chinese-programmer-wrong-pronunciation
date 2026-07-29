# Chinese Programmer Wrong Pronunciation

An Android application designed to help Chinese programmers learn the correct pronunciation of common technical terms and English words frequently mispronounced within the programming community.

## Features

- **Comprehensive Word List**: A curated list of programming-related terms (e.g., AJAX, Azure, Cache, Git, SQL) with their correct and common incorrect pronunciations.
- **Audio Pronunciation**: Integrated audio playback to hear the correct pronunciation of words.
- **Dynamic Data Sourcing**: The app intelligently fetches the latest word list from a remote GitHub repository, with a local fallback mechanism if the network is unavailable.
- **Offline Audio**: Pronunciation files are cached locally after the first download to allow offline listening.

## Technical Stack

- **Language**: Java
- **Platform**: Android
- **Networking**: OkHttp
- **Reactive Programming**: RxJava
- **UI Components**: Android Jetpack (Data Binding, RecyclerView)
- **Architecture**: Factory Pattern for data sourcing (`IWordsFactory`) and Singleton for resource management (`SoundManager`).

## Installation

To build and run this project locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/a3349384/chinese-programmer-wrong-pronunciation.git
   ```
2. Open the project in **Android Studio**.
3. Sync Gradle files to download the necessary dependencies (OkHttp, RxJava, etc.).
4. Run the app on an Android emulator or a physical device.

## Usage

1. **Browse Words**: Scroll through the list of technical terms.
2. **Learn Pronunciation**: 
   - The **blue** text represents the correct pronunciation.
   - The **red** text represents commonly wrong pronunciations.
3. **Listen**: Tap on a word to play its audio pronunciation.
4. **Menu**: Use the options menu to view the data source or the project source code.

## Data Structure

The application parses a Markdown file (`pronunciation.md`) with the following format:
`| word [audio_link] | ✅ [Correct Pronunciation] | ❌ [Wrong Pronunciation] |`
