# Configuration

**Feel free to add Consult-related configuration snippets here!**

## Narrowing which-key help without delay

After pressing `consult-narrow-key`, the which-key menu should appear immediately. See https://github.com/minad/consult/issues/191.

~~~ elisp
(defun immediate-which-key-for-narrow (fun &rest args)
  (let* ((refresh t)
         (timer (and consult-narrow-key
                    (memq :narrow args)
                    (run-at-time 0.05 0.05
                                 (lambda ()
                                   (if (eq last-input-event (elt consult-narrow-key 0))
                                       (when refresh
                                           (setq refresh nil)
                                           (which-key--update))
                                     (setq refresh t)))))))
    (unwind-protect
        (apply fun args)
      (when timer
        (cancel-timer timer)))))
(advice-add #'consult--read :around #'immediate-which-key-for-narrow)
~~~

# Commands

**Feel free to add Consult-related command snippets here!**
