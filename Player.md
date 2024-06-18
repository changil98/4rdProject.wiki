# Player

### - Code
<details>
<summary>Player</summary>
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    private Animator animator;

    public GameObject gameover;

    private void Awake()
    {
        animator = GetComponentInChildren<Animator>();
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.tag == "Car")
        {
            animator.SetBool("Crash", true);
            Debug.Log("Â÷¿¡ ºÎµúÈû");

            Invoke("GameOver", 0.5f);
        }
        else if (other.gameObject.tag == "Water")
        {
            Debug.Log("ÀÍ»ç...");

            Invoke("GameOver", 0.1f);
        }
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.tag == "Boat")
            transform.SetParent(collision.gameObject.transform);
        else
            transform.SetParent(null);
    }

    private void GameOver()
    {
        Time.timeScale = 0f;
        gameover.SetActive(true);
    }
}
```
</details>


***

<details>
<summary>PlayerController</summary>
```
using System.Collections;
using System.Collections.Generic;
using Unity.VisualScripting;
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour
{
    private Animator animator;

    public LayerMask objLayerMask;

    private bool move = false;

    private void Awake()
    {
        animator = GetComponentInChildren<Animator>();
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.W) && move == false)
        {
            if (Physics.Raycast(transform.position + (transform.up * 0.5f), Vector3.forward, 1f, objLayerMask))
            {
                Debug.Log("닿았다.");
                return;
            }
            else
            {
                move = true;

                StartCoroutine("JumpAni");

                transform.Translate(new Vector3(0, 0, 1));

                if (transform.GetChild(0).rotation.y != 0)
                {
                    transform.GetChild(0).rotation = Quaternion.Euler(0, 0, 0);
                }
            }
        }
        else if (Input.GetKeyDown(KeyCode.S) && move == false)
        {
            if (Physics.Raycast(transform.position + (transform.up * 0.5f), Vector3.back, 1f, objLayerMask))
            {
                Debug.Log("닿았다.");
                return;
            }
            else
            {
                move = true;

                StartCoroutine("JumpAni");

                transform.Translate(new Vector3(0, 0, -1));

                if (transform.GetChild(0).rotation.y != 180)
                {
                    transform.GetChild(0).rotation = Quaternion.Euler(0, 180, 0);
                }
            }
        }
        else if (Input.GetKeyDown(KeyCode.A) && move == false)
        {
            if (Physics.Raycast(transform.position + (transform.up * 0.5f), Vector3.left, 1f, objLayerMask))
            {
                Debug.Log("닿았다.");
                return;
            }
            else
            {
                move = true;

                StartCoroutine("JumpAni");

                transform.Translate(new Vector3(-1, 0, 0));

                if (transform.GetChild(0).rotation.y != -90)
                {
                    transform.GetChild(0).rotation = Quaternion.Euler(0, -90, 0);
                }
            }
        }
        else if (Input.GetKeyDown(KeyCode.D) && move == false)
        {
            if (Physics.Raycast(transform.position + (transform.up * 0.5f), Vector3.right, 1f, objLayerMask))
            {
                Debug.Log("닿았다.");
                return;
            }
            else
            {
                move = true;

                StartCoroutine("JumpAni");

                transform.Translate(new Vector3(1, 0, 0));

                if (transform.GetChild(0).rotation.y != 90)
                {
                    transform.GetChild(0).rotation = Quaternion.Euler(0, 90, 0);
                }
            }
        }

        move = false;
    }

    IEnumerator JumpAni()
    {
        animator.SetBool("Jump", true);
        yield return new WaitForSeconds(0.2f);
        animator.SetBool("Jump", false);
    }
}
```
</details>