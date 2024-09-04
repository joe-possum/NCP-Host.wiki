Make virtual Python sandbox
<pre>
enospc@lenovo:~/San_Jose$ python3 -m venv venv
enospc@lenovo:~/San_Jose$ source venv/bin/activate
(venv) enospc@lenovo:~/San_Jose$ popd
~/San_Jose/2024.6.1/app/bluetooth/example_host/bt_host_esl_ap
(venv) enospc@lenovo:~/San_Jose/2024.6.1/app/bluetooth/example_host/bt_host_esl_ap$ python3 -m pip install -r requirements.txt
</pre>

Build universe
<pre>
(venv) enospc@lenovo:~/San_Jose/2024.6.1/app/bluetooth/example_host/bt_host_esl_ap$ make
</pre>
