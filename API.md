Llamadas a la API:

* /api/museus
* /api/museus/{museu_id}
* (Petición POST) /api/museus
* /api/museus/?{campo=dato}&?{campo=dato}
* (Petición DELETE) /api/museus/{museu_id}


museus (GET)
***
<table>
    <thead>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>GET /api/museu/{museu_id}</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Values</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>museu_id</td>
            <td>Integer</td>
            <td>id del museo del cual queremos ver los datos</td>
        </tr>
    </tbody>
</table>