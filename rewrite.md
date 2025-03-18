import React from 'react';

const SongList = ({ song_catalog, buySong, window }) => {
    const songListStyle = {
        // Define your styles here
    };

    const tableStyle = {
        // Define your styles here
    };

    return (
        <div style={songListStyle}>
            <table style={tableStyle}>
                <thead style={tableStyle}>
                    <tr>
                        <th>Artist</th>
                        <th>Song Name</th>
                        <th>Price (NEAR)</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    {song_catalog.map(([accountId, songList]) => (
                        <tr key={accountId}>
                            <td>{accountId}</td>
                            <td>
                                {songList.songs.map((songinfo, index) => (
                                    <div key={index}>
                                        {songinfo.song_name}
                                    </div>
                                ))}
                            </td>
                            <td>
                                {songList.songs.map((songinfo, index) => (
                                    <div key={index}>
                                        {songinfo.price}
                                    </div>
                                ))}
                            </td>
                            <td>
                                {songList.songs.map((songinfo, index) => (
                                    <button
                                        key={index}
                                        style={{ display: 'block' }}
                                        onClick={() => buySong(songinfo, accountId)}>
                                        Buy
                                    </button>
                                ))}
                            </td>
                            <td>
                                {songList.songs.map((songinfo, index) => (
                                    <div key={index}>
                                        {window.accountId === accountId && (
                                            <button onClick={() => handleDelete(songinfo, accountId)}>
                                                Delete
                                            </button>
                                        )}
                                    </div>
                                ))}
                            </td>
                        </tr>
                    ))}
                </tbody>
            </table>
        </div>
    );
};

const handleDelete = (songinfo, accountId) => {
    // Add your delete logic here
    console.log('Deleting song:', songinfo, 'by artist:', accountId);
};

export default SongList;
Key Changes:
Destructuring: Destructured the song_catalog array to make the code more readable.
Logical Conditions: Moved the delete button logic into a separate function handleDelete for better separation of concerns.
Styling: Kept the styles as inline styles for simplicity, but you can move them to a CSS module or styled-components for better maintainability.
Comments: Removed redundant comments and added a placeholder for the delete logic.
Notes:
window Object: In Next.js, the window object is not available on the server side. If you need to access it, ensure you check if typeof window !== 'undefined' to avoid server-side rendering issues.
Delete Logic: The handleDelete function is a placeholder. You should implement the actual delete logic as needed.