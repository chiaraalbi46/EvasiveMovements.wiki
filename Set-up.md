# Installed
`conda install -c conda-forge opencv`   
`conda install pytorch torchvision torchaudio cudatoolkit=10.2 -c pytorch`   
`conda install -c conda-forge tmux` --> after the activation of the conda environment (`conda activate evasion`)

# Command execution

`python create_csv_file.py --input_path='/home/aivdepth/EvasiveMovements/sequences/' --depth='False' --type='train' --len_seq=10`   
`python frames_extraction.py`   

`python zed1.py path_to_svo_file/filename.svo`   
`python zed1.py path_to_svo_file/filename.svo  path_to_json_folder/` (if you want to save the json file with 'trajectories')

# Utilities
`nano .gitignore`  --> to update the .gitignore file

## Static IP

- Apri prompt come amministratore
- `netsh interface ip set address "Connessione di rete" static ip_statico maschera_di_rete gateway`

ES: netsh interface ip set address "Ethernet" static 192.168.0.237 255.255.255.0 192.168.0.1

NB: per connessione di rete (cosa mettere tra virgolette) controllare con ipconfig il nome della connessione cui si vuole attribuire l'ip statico. Ad esempio Ethernet (quando attaccato) potrebbe risultare "Ethernet 2" o altro.