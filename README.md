# Telehealth patient check, Windows .NET version

Confirms the patient before a video visit starts. This is the Windows .NET version, written in C#.

Patient takes a selfie in the waiting room. The clinician sees pass or fail, not the image.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

Feel free to copy any of this into your own project.
