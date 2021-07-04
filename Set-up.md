# Installed
`conda install -c conda-forge opencv`   
`conda install pytorch torchvision torchaudio cudatoolkit=10.2 -c pytorch`   
`conda install -c conda-forge tmux` --> after the activation of the conda environment (`conda activate evasion`)

# Command execution

`python create_csv_file.py --input_path='/home/aivdepth/EvasiveMovements/sequences/' --depth='False' --type='train' --len_seq=10`   
`python frames_extraction.py`

# Utilities
`nano .gitignore`  --> to update the .gitignore file