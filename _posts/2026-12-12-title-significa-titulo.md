---
title: "TITLE significa, simplesmente, título"
date: 2026-12-12
---

=== Guia Inteligente de Compras — Black Friday ===
Produto pesquisado: Cafeteira elétrica

Analisando produto e gerando guia...

Traceback (most recent call last):
File "/app/main.py", line 19, in <module>
main()
File "/app/main.py", line 15, in main resultado = consultar_llm(mensagens, config)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/app/src/llm_client.py", line 11, in consultar_llm response = client.chat.completions.create(
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/openai/_utils/_utils.py", line 298, in wrapper return func(*args, **kwargs)
^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/openai/resources/chat/completions/completions.py", line 1611, in create return self._post(
^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/openai/_base_client.py", line 1479, in post return cast(ResponseT, self.request(cast_to, opts, stream=stream, stream_cls=stream_cls))
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/openai/_base_client.py", line 1253, in request raise self._make_status_error_from_response(err.response) from None openai.InternalServerError: Error code: 502
