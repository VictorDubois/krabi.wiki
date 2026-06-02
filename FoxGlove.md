# Connect to Foxglove

You can take any PC, on which you install [Foxglove](https://foxglove.dev/).

Connect to the Raspi, ideally on ethernet (192.168.21.21) to have a good bandwidth. Otherwise it is also possible on wifi (check the IP on the GUI):
- `ssh ubuntu@192.168.21.21`

"Open connection":

<img width="500" height="450" alt="Capture d’écran du 2026-05-31 17-15-45" src="https://github.com/user-attachments/assets/5e691bb6-c0f4-49c3-a172-1abed38d03b2" />

`ws://192.168.21.21:8765` (adapt to wifi ip if relevant)

<img width="450" height="250" alt="Capture d’écran du 2026-05-31 17-16-11" src="https://github.com/user-attachments/assets/5f22457b-71a0-4d94-9c30-61145252a1cc" />

# Import a layout
A layout contains all the panels pre-configured. It is persistent, no need to do that everytime.

Here is mine for Krabi (as of 02/06/2026): [AnalyseKrabi_2.json](https://github.com/user-attachments/files/28506965/AnalyseKrabi_2.json)

To import, click on the top-left icon, then on "Layout"

<img width="150" height="230" alt="Capture d’écran du 2026-06-02 13-57-30" src="https://github.com/user-attachments/assets/7fda26a9-e118-4fdf-9ca6-cea5bbcff9e4" />

Then on "+ Add", "Import personnal layout", and select your file

<img width="300" height="200" alt="Capture d’écran du 2026-06-02 13-57-44" src="https://github.com/user-attachments/assets/ef52a393-b31e-4acf-84fa-b72915b2ba4e" />

You should then have all of these tabs

<img width="1485" height="193" alt="image" src="https://github.com/user-attachments/assets/028ec072-ce10-46d4-9c83-b931f4794f33" />

- MainView: 3D + video + some graphs + some states
- Diag: the diagnostic messages (same as on the GUI)


