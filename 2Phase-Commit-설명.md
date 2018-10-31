1Phase - DB Log에 내용 적고 OK
2Phase - 실제 commit이나 rollback을 수행한다.

Coordinator가 2Phase 중 Crash가 발생하면 상태를 Pending으로 변경하고 계속 시도한다. 이때 해당 레코드를 접근하면 
ORA-02049: time-out: distributed transaction waiting for lock가 발생한다.

해당 DB의 Crash가 해결되지 않은 상태에서 Coordinator가 죽으면 Crash 된 DB가 추후 살아 나더라도 해당 레코드 참조 시 ORA-01591: lock held by in-doubt distributed transaction '4.24.3026' 가 발생한다.

이때는 해당 DB의 정상화를 위하여 DBA가 rollback force 혹은 commit force를 통해 작업을 정리해 준다.